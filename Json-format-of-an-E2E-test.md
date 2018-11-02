An E2E test file shows the engine how to run the steps of an end-to-end test. This file has all the definitions of what program to launch, what the steps to do, and all related information. The following is an example of notepad test.

The format is for v1.1.2 and later. The properties are explained inline in the following example.

```json
{
  "FullName": "Notepad open file and verify content test",    <-- Full name of the end-to-end test 
  "ShortName": "notepadopenfiletest",                         <-- Short name of the end-to-end test. We may need it later.
  "LastUpdated": "2018-07-01 13:14",                          <-- Just a time record for you.
  "Skip": "false",                                            <-- Ask Engine to skip ? Default to false.
  "ProgramToLaunch": "notepad.exe",                           <-- The target test program
  "MakeLaunchedProgramMaximized": "false",                    <-- Make the test program maximized ? Default to true.
  "Steps": [
    {
      "Target": "text",                <-- text or image
      "Search": "File",                <-- If target is text, then it is the text you want to search on screenshot.
                                       <-- if target is image, then it is the file path of the image you want to search.
      "ScreenArea": ["top-left"],      <-- Screen area to search target. 
                                           Possible values: top, down, left, right, top-left, top-right, down-left, down-right, center
                                           Sequence of items means search priority.
      "Action": "mouse.click",         <-- When text or image is found, what action you want to do ?
                                           Possible values are mouse.click, mouse.moveto, mouse.doubleclick, and keybaord.sendkeys
                                                              
      "Waiting": "1",                  <-- How many seconds do you want to wait when this step is done. Default to 0.
      "FailureReport": "true",         <-- Stop the program if this step fails. Default to true.
      "Retry": "1"                     <-- If this step fails, specify the times you want to retry. Default to 0.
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
      "Target": "",                              <-- For keyboard action, no need to specify this property.
      "Search": "",                              <-- For keyboard action, no need to specify this property.
      "ScreenArea": [],                          <-- For empty screen area, default to full screen.
      "Action": "keyboard.sendkeys",
      "ActionArgument": "c:\\temp\\test1.txt",   <-- For keyboard action, the value of this property is the characters to be input.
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

## Screen area definition
![Screen area definition](https://github.com/yihcheng/BlogContent/blob/master/blogpics/project2020-screenarea.JPG?raw=true)

Green area is the center area. Top and down are half of height. Left and right are half of width. The top-left corner of green area is 25% of height and 25% of width. The down-right corner of green area is 75% of height and 75% of width.