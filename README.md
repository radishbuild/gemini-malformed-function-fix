# \[Guide\] Fix for Malformed Function Call Error in Gemini

We have been facing this error persistently in a few of our prompts. Specifically, we noticed that this happens where tool inputs are an array of objects. Similar reports in github issues ([link](https://github.com/langchain-ai/langchain-google/issues/725), [link](https://github.com/google/adk-python/issues/9)) indicate it happens for other users when longer strings are requested in function inputs.

Searching through forums and responses from chatgpt/gemini were of little help, always suggesting to check that the function name, and if parameters and their descriptions are appropriate. We iterated on this a few times with little improvement.

Here are the set of things that worked for us:

1. Adding Instructions to not generate python code instead generate function call  
2. (Golang only) Retry with finish message from malformed function call error  
3. (Both Python and Golang) Retry with function calling config mode as Any

## 1\. Adding instructions to not generate python code instead generate function call

From [Google AI Studio \> Logs and Datasets](https://aistudio.google.com/logs), we noticed that when the model failed with a malformed function call, its `finishMessage` showed that it generated python code for the function call instead of the json schema. This user report ([link](https://github.com/google/adk-python/issues/9)) on github also suggests the same.

```
{
  "candidates": [
    {
      "content": {},
      "finishReason": "MALFORMED_FUNCTION_CALL",
      "finishMessage": "Malformed function call: print(default_api.save_scenarios(scenarios=[\n    default_api.SaveScenariosScenarios(title='Project Manager Feedback', description='''**User\\'s Role and Context:** A new Project Manager for Quality Improvement at a large urban hospital.\n**Specific Situation or Problem:** The Project Manager has developed a comprehensive proposal to reduce ED wait times, focusing on a new triage system and fast-track pathways. They are seeking a critical......
```

It also tries to use `default_api` as namespace for the function.Our best guess is abundance of this pattern in training data because of [swagger codegen](https://stackoverflow.com/questions/38293236/swagger-swagger-codegen-maven-plugin-generate-default-api-interface).

To circumvent this, we appended the following to our prompts.

```
## Function Calling
- When calling functions, output the function name exactly as defined. Do not prepend 'default_api.' or any other namespace to the function name.
```

Just this change itself reduced the occurrence of the error significantly. However, not completely. We still consider this intervention important because it does improve the performance without adding any latency, compared to the next two.

## 2\. (Golang only) Retry with finish message from malformed function call error

In the Golang SDK, we did get access to the correct finishMessage in response. This allowed us to build a retry while providing what the model did wrong. It is important to have the full `finishMessage`, otherwise this retry does not work reliably. This didn’t work in the Python SDK for us because somehow it always gives `finish_message` as `None`.

```
res, err := chat.SendMessage(ctx, parts...)
...error-handling...

finishReason = res.Candidates[0].FinishReason
...check-if-reason-is-malformed-function-call...

finishMessage = res.Candidates[0].FinishMessage

retryMessage = fmt.Sprintf("You replied with Python code instead of a valid tool call.\n%s\nPlease try again and generate the correct tool call object.", finishMessage)
```

This only works if finishMessage is not empty. This is because if you check the history (in the gemini’s multi-turn [chat api](https://ai.google.dev/gemini-api/docs/text-generation#multi-turn-conversations), using `chat.GetHistory()`), it doesn’t contain the malformed function response. If the finishMessage with the python code is not supplied in the retry message, the model tends to steer in the different direction like asking follow-up questions. This is where the 3rd intervention comes in.

## 3\. (Both Python and Golang) Retry with function calling config mode as Any

In Python SDK, `finish_message` seems to always be `None`, even though Google AI Studio Logs show that it is populated. In this case, we changed our approach to retry to first overwrite the function calling config mode to ‘ANY’, only for the retry turn, and then switch back to ‘AUTO’. This forces the model to call a function only for the retry turn, and in doing so it seems to do it correctly.

```
new_chat = client.chats.create(
    model="gemini-2.5-flash",
    config=genai.types.GenerateContentConfig(
        system_instruction=<your-system-prompt>,
        tools=[fns],
        temperature=0.0,
        top_p=0.0,
        top_k=1.0,
        tool_config=genai.types.ToolConfig(
            function_calling_config=genai.types.FunctionCallingConfig(
                    mode=ANY
            ),
        ),
    ),
    history=chat.get_history(),
)
```

Here is the link to the notebook showing both the failure and the fix: [gemini_retry_fix.ipynb](gemini_retry_fix.ipynb)

The combination of three approaches brought down the user-facing occurrence of this error to near zero for us.

