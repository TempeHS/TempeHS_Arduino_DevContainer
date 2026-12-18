# How to Ask Effective Copilot Questions

This guide helps students get better answers from GitHub Copilot while using the Arduino Grove sensor knowledge base.

## Include the Essential Context

Every question should identify:

- The sensor or sensors in use
- The Arduino board, usually Arduino Uno R4 WiFi
- The Grove port and connection type
- The desired behaviour
- What currently happens instead
- Any relevant error message or Serial Monitor output

## Troubleshooting Template

```text
I am using [sensor name] on Grove port [port].
My Arduino board is [board].
The problem is [observed behaviour].
I expected [expected behaviour].
The code shows [brief code summary or error].
Please reference the relevant docs/sensors guide.
```

## Integration Template

```text
I want to combine [sensor 1] on [port] with [sensor 2 or actuator] on [port].
The desired behaviour is [goal].
I have already tried [steps already completed].
Please explain the approach and reference the relevant repository documentation.
```

## Examples

**Good:** “My Grove ultrasonic ranger is on D5, but the Serial Monitor always prints 0. Please check `docs/sensors/ultrasonic-ranger/README.md` and suggest hardware and software checks.”

**Good:** “I want to combine a Grove button on D3 with an LED on D5. Pressing the button should toggle the LED. Please explain the code and reference the relevant sensor guides.”

**Good:** “My light sensor is on A0, but it is returning the expected 0-16383 range on an Arduino Uno R4. The LED on D5 is flickering; please review my debounce approach.”

## Follow-Up Questions

Include a new observation or error when continuing a conversation. For example:

- “The sensor now returns 16383 in both light and dark conditions.”
- “I corrected the wiring, but the library now reports `undefined reference`.”
- “The hardware works; please explain how to adapt the code for two sensors.”
