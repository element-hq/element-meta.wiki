# Community Testing Session
## Introduction
The purpose of this document is to describe the process of running a Community Testing Session from an internal perspective.

The Community Testing Sessions are here to give users the opportunity to be involved in making Element great, as described [here](https://github.com/vector-im/element-meta/wiki/Community-testing).

If this is your first time running a testing session, you might want to read this whole document to get a better understanding of what is expected of you. Later, you can use the checklist provided at the bottom as a reminder of the steps you need to take.

## Preparation
Before we begin, we need to pick a date and time when the session will occur. This is preferably outside of working hours, as we want as many people to attend as possible.

The next thing we need is a document containing test cases and a template for filing issues. There are many examples of previous test sheets [here](https://drive.google.com/drive/u/1/folders/1Ah3yjGHLWC3-nZzyycp8XtgmW_hhVrFX).

When creating a new document on Google Drive, keep in mind that only the author has the permission to share it with others. Also, there might be some users who prefer not to use Google’s products, so it’s a good idea to provide the testing document in some other online tools - [framacalc](https://framacalc.org/abc/en/) being one of them.

## Announcements
Once the preparation has been done, we can change the title of the [Element Community Testing](https://matrix.to/#/#element-community-testing:matrix.org) room and post an update about what we’re testing and when. Here’s an example of such a message:

@room Next testing session is on Monday, 7th Feb at 15:30 UTC / 16:30 CET.
* We will be testing the new Search feature
* Please fill in the [consent form](https://docs.google.com/forms/d/1yb18LBQHAf-MdIK_EjdikjBCVXukLCkur2_hyclSvcQ/edit) (you only need to do this once for all testing sessions)
* Request access to the [testing sheet](https://docs.google.com/spreadsheets/d/1wGWbmc8VxAzn70qBFxz-PobNBPuuJMKIpj7DykrWzBo/edit#gid=1927161576) or use this [framacalc](https://lite.framacalc.org/mjdsj8bloq-9sd4)
* Links for the call and Netlify build for testing will be shared at the starting time

Next we need to sync with Marketing and ask them to publicise our Community Testing Session. Here’s an example of what a tweet could look like:

![Tweet](https://i.postimg.cc/GtMCWXNs/tweet.png)

Finally, we should add an event to the company's internal FYI calendar to let people know that the session is happening.

## Going into the session
Before the session begins, we should start a Jitsi call at meet.element.io/CommunityTesting and let attending team members know that they can join a few minutes earlier. We need to make sure that our testing sheet has a link to the actual build we’re testing.

Whenever a new external user requests access to the testing sheet, we need to check that they’ve filled out the [consent form](https://docs.google.com/forms/d/1yb18LBQHAf-MdIK_EjdikjBCVXukLCkur2_hyclSvcQ/edit). We need to have their consent to store their username and test results to comply with GDPR requirements.

When it’s time to start the session, we can quote the previous message we’ve sent to the Element Community Testing room and update it with the link to the Jitsi call.

Once people join, we should give a brief introduction on what we’ll be testing. If there are any new members, we can share our screen and go over some test cases.

Also, there are a few things worth mentioning to everyone at this point:
* netlify builds are technically not secure as they’re not built in-house. Therefore, we recommend that people use test accounts, as opposed to their main accounts during the session
* test cases are here just to give us a rough idea of what we’re testing. Going beyond test cases and exploring new features (that are in scope) in our own ways is strongly encouraged
* screenshots and recordings of defects can often be of great help to the person fixing them

During the session, we’ll want to keep an eye out for any issues that have been found and triage them as we go. If there are any duplicate issues, we should mark them accordingly. If a defect requires filing a GitHub issue, we should link the issue to the defect - we can ask testers to file the issues that they have found.

## Checklist
- [ ] first-timers need to fill out the consent form
- [ ] test cases need to be prepared
- [ ] pick a time outside of working hours
- [ ] add an event to FYI calendar
- [ ] publicise (marketing)
- [ ] make sure we have the latest build
- [ ] change the topic of Element Community Testing room
- [ ] announce the session in the room
- [ ] share the call link
- [ ] triage issues while the session is running
