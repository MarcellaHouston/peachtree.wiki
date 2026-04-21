## 3rd Party Tools and APIs
- [Amazon Transcribe](https://aws.amazon.com/transcribe/getting-started)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/getting-started/)

## Libraries
- [Flask](https://flask.palletsprojects.com/en/stable/)
- [SQLite](https://sqlite.org/index.html)
- [ChromaDB](https://docs.trychroma.com/docs/overview/getting-started)

## SDKs
- iOS SDK (included with Xcode 26)

# Build and Run
Before development, make sure to follow the instructions for [Getting Started with iOS Development](https://reactive.eecs.umich.edu/asns/getting-started-ios#getting-started-with-ios-development)

To get started with Reach, follow these steps:

## Obtain Reach Source Code

Navigate to your preferred directory on your Mac
```bash
cd [your directory]
```

Clone this repository to your Mac by running the following command:
```bash
git clone https://github.com/MarcellaHouston/peachtree
```

Navigate to the project directory 
```bash
cd peachtree 
```

## Edit this title - backend server, running environment, installing dependencies, etc
*This is assuming the user is now in the correct root project directory (peachtree) that includes the src folder*

```bash
Sample terminal command
```
.
.
.

## Running Reach on Xcode 

Open Xcode and create a new project, as per [iOS Development instructions](https://reactive.eecs.umich.edu/asns/getting-started-ios#getting-started-with-ios-development). Select "app", then press "next".

Name your product, select a team from the dropdown, make sure interface is "SwiftUI", language is "Swift", and press "next".

Save the project in the same directory that you cloned from Github, "peachtree".

Then navigate to this directory on your finder and go into a folder labeled "Reach" that contains the correct Swift files. You should see "Assets.xcassetts" as one of the folders. Do not press into it.

Navigate to Xcode and delete all the files from the left panel to avoid any duplicates. Go back to the currently open Reach folder on your directory and drag all of the files into the left panel on your currently open Xcode project.

Before you can successfully run this app, you will need to correctly set microphone permissions. Navigate to the top of the file navigator on the left panel and select the project file. It should be called "Reach" and have the Xcode logo on it. A menu should appear. Navigate to "Targets" on its left panel and press "Reach". On the top menu, press "Info". On the list of keys, hover over any of them and press the "+" to add a key. On the dropdown select "Privacy - Microphone Usage Description", for the Value cell type in a message that would appear to the user when requesting the device's permission to use its microphone (ex. "Reach requires microphone usage for the user to record and send audio files").

Now you can successfully run the app, making sure to select a compatible device from the top of the page, such as an iOS 17 pro.


Happy goal setting!

