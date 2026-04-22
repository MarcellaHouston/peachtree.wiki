## 3rd Party Tools and APIs
- [Amazon Transcribe](https://aws.amazon.com/transcribe/getting-started)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/getting-started/)

## Libraries
- [Flask](https://flask.palletsprojects.com/en/stable/quickstart/)
- [SQLite](https://docs.python.org/3/library/sqlite3.html#sqlite3-tutorial)
- [ChromaDB](https://docs.trychroma.com/docs/overview/getting-started)

## SDKs
- iOS SDK (included with Xcode 26)

# Build and Run
Before development, make sure to follow the instructions for [Getting Started with iOS Development](https://reactive.eecs.umich.edu/asns/getting-started-ios#getting-started-with-ios-development)

To get started with Reach, follow these steps:

## Obtain Reach Source Code

Navigate to your preferred directory on your Mac where the `peachtree` directory should reside
```bash
cd [your directory]
```

Clone this repository to your Mac:
```bash
git clone https://github.com/MarcellaHouston/peachtree
```

Navigate to the project directory 
```bash
cd peachtree 
```

## Set up server on AWS Console
- [Create an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) with t3a.micro instance type, exposing inbound and outbound traffic on ports 80 and 22 in the security group. Add your SSH key-pair to the EC2 instance.
- [Obtain and associate an elastic IP with your EC2 instance](https://enterprise.arcgis.com/en/server/10.3/cloud/amazon/allocate-elastic-ip-and-associate-with-your-instance.htm)
- [Allocate 15 GB for the attached EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/requesting-ebs-volume-modifications.html) and [extend the file system on EC2](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html).

## Set up environment on EC2

Follow all previous steps, and:

Create and activate a virtual environment
```bash
python3 -m venv ../venv
source ../venv/bin/activate
```

Install packages in requirements.txt
```bash
pip install -r requirements.txt
```

Create a systemd service:
```bash
sudo nano /etc/systemd/system/peachtree.service
```

[Get AWS secret key for your account](https://aws.amazon.com/blogs/security/wheres-my-secret-access-key/) and paste the following, replacing \<id\>, \<key\>, and \<user\>s with the AWS credentials and the Ubuntu user.
```text
Description=Gunicorn instance to serve Peachtree Flask App
After=network.target

[Service]
Environment="AWS_ACCESS_KEY_ID=<id>"
Environment="AWS_SECRET_ACCESS_KEY=<key>"
Environment="AWS_DEFAULT_REGION=us-east-2"
User=<user>
Group=www-data
# The root folder of your project
WorkingDirectory=/home/ubuntu/peachtree/src/backend
# The path to the 'gunicorn' executable inside your virtual environment
ExecStart=/home/<user>/venv/bin/gunicorn \
    --workers 1 \
    --timeout 600 \
    --bind 127.0.0.1:8000 \
    wsgi:app

# Restart the app automatically if it crashes
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable the systemd service
```bash
sudo systemctl daemon-reload
sudo systemctl start peachtree
sudo systemctl enable peachtree
```

Create a Nginx configuration
```
sudo nano /etc/nginx/sites-available/peachtree
```

Paste the following into the Nginx configuration, replacing \<ip\> with your AWS elastic IP address.
```text
server {
    listen 80;
    server_name <ip>;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

}
```
Note that if port 8000 is in conflict, you may change the string `http://127.0.0.1:8000` in both files to reflect your preferred port.

Next, create a symlink to enable the site, and restart the Nginx process
```bash
sudo ln -s /etc/nginx/sites-available/peachtree /etc/nginx/sites-enabled
sudo nginx -t  # Tests the configuration for syntax errors
sudo systemctl restart nginx
```


## Running Reach on Xcode 

Open Xcode and create a new project, as per [iOS Development instructions](https://reactive.eecs.umich.edu/asns/getting-started-ios#getting-started-with-ios-development). Select "app", then press "next".

Name your product, select a team from the dropdown, make sure interface is "SwiftUI", language is "Swift", and press "next".

Save the project in the same directory that you cloned from Github, "peachtree".

Then navigate to this directory on your finder and go into a folder labeled "Reach" that contains the correct Swift files. You should see "Assets.xcassetts" as one of the folders. Do not press into it.

Navigate to Xcode and delete all the files from the left panel to avoid any duplicates. Go back to the currently open Reach folder on your directory and drag all of the files into the left panel on your currently open Xcode project.

Before you can successfully run this app, you will need to correctly set microphone permissions. Navigate to the top of the file navigator on the left panel and select the project file. It should be called "Reach" and have the Xcode logo on it. A menu should appear. Navigate to "Targets" on its left panel and press "Reach". On the top menu, press "Info". On the list of keys, hover over any of them and press the "+" to add a key. On the dropdown select "Privacy - Microphone Usage Description", for the Value cell type in a message that would appear to the user when requesting the device's permission to use its microphone (ex. "Reach requires microphone usage for the user to record and send audio files").

Now you can successfully run the app, making sure to select a compatible device from the top of the page, such as an iOS 17 pro.


Happy goal setting!

