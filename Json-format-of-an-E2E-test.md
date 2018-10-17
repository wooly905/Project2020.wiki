An E2E test file shows the engine how to run the steps of an end-to-end test. This file has all the definitions of what program to launch, what the steps to do, and all related information. The following is an example of notepad test.

The format is for v1.1.2 and later.
```json
{
  "FullName": "Notepad open file and verify content test",
  "ShortName": "notepadopenfiletest",
  "LastUpdated": "2018-07-01 13:14",
  "Skip": "false",
  "ProgramToLaunch": "notepad.exe",
  "Steps": [
    {
      "Target": "text",
      "Search": "File",
      "ScreenArea": "top-left",
      "Action": "mouse.click",
      "Waiting": "1",
      "FailureReport": "true",
      "Retry": "1"
    },
    {
      "Target": "text",
      "Search": "Open...",
      "ScreenArea": "top-left",
      "Action": "mouse.click",
      "Waiting": "1",
      "FailureReport": "true"
    },
    {
      "Target": "",
      "Search": "",
      "ScreenArea": "",
      "Action": "keyboard.sendkeys",
      "ActionArgument": "c:\\temp\\test1.txt",
      "Waiting": "2",
      "FailureReport": "true"
    },

    {
      "Target": "text",
      "Search": "Open",
      "ScreenArea": "center",
      "Action": "mouse.click",
      "Waiting": "2",
      "FailureReport": "true"
    },
    {
      "Target": "text",
      "Search": "This is awesome",
      "ScreenArea": "left",
      "Waiting": "2",
      "FailureReport": "true"
    }
  ]
}
```

You may find more examples in [E2Efiles](https://github.com/yihcheng/Project2020/tree/master/Engine/E2Efiles) folder.

To be continued...