# Community testing Element Web

Element is released every two weeks to bring all the latest features to our users. The release is normally made on a Monday and the release candidate (RC) is available for testing from the previous Tuesday (that’s almost a week to test!). RCs are deployed to [https://staging.element.io](https://staging.element.io), where they can be tried and tested by everyone.

Testing can feel overwhelming when doing it for the first time: where should I start? What should I test? Do I need to test what others already tested? We have set-up [a Matrix room for community testing of Element](https://matrix.to/#/#element-community-testing:matrix.org), and bi-weekly testing session to do it together. Note that you can participate in testing without joining the call!

We are currently running the user testing initiative on Web and we hope to expand it to include Android and iOS.

## Getting Started


### Joining the testing sessions

To get started, please join our [Matrix room for community testing of Element](https://matrix.to/#/#element-community-testing:matrix.org) and have a look at the room description. It should contain the link to the spreadsheet we are going to use for the session. Make sure you are on the `Overview` tab of the spreadsheet.

You should see a table like the one below. The first thing you need to fill out is on line 7. Focus on the next empty column, and type in your Matrix ID. This information is needed so we can contact you if we can’t reproduce the errors you found.

Down one line, on line 8 you can enter your operating system. It can be one of Linux, Windows or macOS. Feel free to tell us which distribution you are using if you are using Linux. 

On the next line enter your browser. It can be one of Chrome, Firefox, Safari or Edge. Finally, on the next line you can enter your browser version. While this information is important to us, don’t panic if it doesn’t look any similar to your neighbour’s browser version! Different distributions can use different formats for the same version.

<!-- Image -->

You can now open the staging version of Element Web **in private browsing mode**: [https://staging.element.io](https://staging.element.io)


### Testing and recording results

You’re now ready to test the staging version of Element! To do so, you need to follow the test cases in the lower left frame of the spreadsheet. In our example, the first step is to create an account on Matrix.org. Click on the test case name, and it will bring you to a document with all the steps you need to follow.

![Screenshot showing list of test cases and people who are testing with a link preview of one test case](https://github.com/vector-im/element-meta/blob/main/wiki-images/testing-test-cases.png)

Before following the steps, head to the `Issues found` tab of the spreadsheet.

![Screenshot of a section of the spreadsheet showing tabs for the different sheets in the document](https://github.com/vector-im/element-meta/blob/main/wiki-images/testing-tabs.png)

You should see the following spreadsheet (with either no value or different ones)

![Spreadsheet showing list of issues found during testing with details and additional information](https://github.com/vector-im/element-meta/blob/main/wiki-images/testing-issue-list.png)

When walking through the steps of the test case, you may notice oddities, unsettling behaviour of the application, unexpected screens, confusing messages, or even failures. If one of these occurs, your first reflex should be to take a screenshot of the anomaly. Then you can fill in the next empty line of the spreadsheet, with the following information column by column:

* Defect is when a feature is broken, whereas an Enhancement is when it could be improved.
* Who found it: if you test alone, list yourself so we can follow up with you for more information; if you test with other people, you can list them as well if that is useful.
* Which test cases you were following: copy and paste the name of the test case you were following. It must be one of the tests listed on the `Overview` tab.
* Description: a short description of what happened.
* Issue already exists: have a quick search through [existing issues](https://github.com/vector-im/element-web/issues) to see if it’s been filed before.
* How does it affect you: write a sentence or two to explain why this issue is a problem for you.
* Steps to reproduce: list detailed steps to explain how someone else can reproduce the issue. Make sure to mention where you are starting, which part of the screen you click (e.g. “the + button in the bottom right corner”), what to expect in between interactions. Use Alt+Return to go to a new line in the cell.
* Do you have a screenshot or a screencast: screenshots and recordings are worth a thousand words. If you have any relevant ones, we can reach out to you to get copies of them.
* Link to the issue on GitHub: if you are filing your own issues or if the issue already exists, you can add a link here so that the issue isn’t duplicated.