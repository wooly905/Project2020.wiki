An E2E test file shows the engine how to run the steps of an end-to-end test. This file has all the definitions of what program to launch, what the steps to do, and all related information. The following is an example of notepad test.

The format is for v1.1.2 and later. The properties are explained inline in the following example.

```json
{
  "FullName": "Notepad open file and verify content test",
  "ShortName": "notepadopenfiletest",
  "LastUpdated": "2018-07-01 13:14",
  "Skip": "false",
  "ProgramToLaunch": "notepad.exe",
  "MakeLaunchedProgramMaximized": "false",
  "Steps": [
    {
      "Target": "text",
      "Search": "File",
      "ScreenArea": ["top-left"],
      "Action": "mouse.click",               
      "Waiting": "1",
      "FailureReport": "true",
      "Retry": "1"
    },
    {
      "Target": "text",
      "Search": "Open...",
      "ScreenArea": ["top-left"],
      "Action": "mouse.click",
      "Waiting": "1",
      "FailureReport": "true"
    },
    {
      "Target": "", 
      "Search": "",
      "ScreenArea": [],
      "Action": "keyboard.sendkeys",
      "ActionArgument": "c:\\temp\\test1.txt",
      "Waiting": "2",
      "FailureReport": "true"
    },
    {
      "Target": "text",
      "Search": "Open",
      "ScreenArea": ["center"],
      "Action": "mouse.click",
      "Waiting": "2",
      "FailureReport": "true"
    },
    {
      "Target": "text",
      "Search": "This is awesome",
      "ScreenArea": ["left-top"],
      "Waiting": "2",
      "FailureReport": "true"
    }
  ]
}
```

You may find more examples in [E2Efiles](https://github.com/yihcheng/Project2020/tree/master/Engine/E2Efiles) folder.

## Properties
1. FullName: Full name of the end-to-end test.
2. ShortName: Short name of the end-to-end test. We may need it later.
3. LastUpdated: Projeg2020 doesn't use it. It's optional and just a time record for your record.
4. Skip: Ask Engine to skip. It's optional and default to false.
5. ProgramToLaunch: The target test program. It's better to have full path to avoid path problem. Project2020 doesn't take care of permission. Please make sure that Project2020 has enough permission to start the test program.
6. MakeLaunchedProgramMaximized: Make the test program maximized when launched. It's optional and default to true.
7: Steps: A set of definitions to define what to do in this end-to-end test.

## Properties in Steps
1. Target: text or image
2. Search: If Target is text, then it is the text you want to search on screenshot.
           If Target is image, then it is the file path of the image you want to search.
3. ScreenArea: Screen area to search target.
               Possible values: top, down, left, right, top-left, top-right, down-left, down-right, center.
               Sequence of items means search priority.
               For empty screen area, default to full screen.
4. Action: When text or image is found, what action you want to do ?
           Possible values are mouse.click, mouse.moveto, mouse.doubleclick, and keybaord.sendkeys
5. Waiting: How many seconds do you want to wait when this step is done. Default to 0.
6. FailureReport: Stop the Project2020 if current step fails. Default to true.
7. Retry: If current step fails, specify the times you want to retry. Default to 0.
8. ActionArgument: For keyboard action, the value of this property is the characters to be input.

## Screen area definition
![Screen area definition](https://github.com/yihcheng/BlogContent/blob/master/blogpics/project2020-screenarea.JPG?raw=true)

Green area is the center area. Top and down are half of height. Left and right are half of width. The top-left corner of green area is 25% of height and 25% of width. The down-right corner of green area is 75% of height and 75% of width.