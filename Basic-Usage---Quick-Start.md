This is a small Quick start guide to get you through the setup. if you follow the steps illustrated below, you should be able to get this running in under one minute.

## What you require to setup this software:
> 1. 2 Gmail accounts, one of them should have 2 factor authentication enabled the other should be affiliated with ChatGPT.
> 2. Enough time to go through the guide.
Please note that the second Gmail account is only necessary if you want to be able to send emails through TalkGPT.
## Credentials
To setup the TalkGPT engine, you need to provide the following credentials:
1. two Gmails, and their equivalent passwords.
2. ChatGPT conversation ID (optional)
3. Gmail app password (optional)
## Obtaining the required credentials
**If you already have these you can skip forward to the next chapter**
First lets start with the Gmail accounts:
In the first Gmail account you are going to have to enter (the one that is going to be used with ChatGPT) CANNOT have 2 factor authentication, this is due to an API limitation and MUST have a valid ChatGPT account with Google Login (although the API supports ChatGPT and Microsoft login we have not implemented support for these login options in our program); in short:

**FIRST GOOGLE ACCOUNT MUST HAVE**
1. > Disabled 2 factor authentication
2. > A valid ChatGPT account which you are able to login to using the "Google" login option

The second google account is optional, although the program will throw a non-fatal error if you ever try to use it without one. This google account allows the user to send Emails through Google using their App Password, although to be able to use an App password you need to have 2 factor authentication enabled. you can search in your google account settings, or online on how to get an App Password; in short:

**SECOND GOOGLE ACCOUNT MUST HAVE**
1. > 2 factor authentication enabled
2. > A working App password which is under the (gmail > PC) option. (you can look this up online)

Now you have all the proper accounts setup for ChatGPT to work. 
lets move on to the ChatGPT conversation ID.
although this is not required, it is almost necessary for the programs other functions (like executing commands).
The way we can tell ChatGPT how to control our computer is through a rule-set; our program comes with one already in it so you don't have to make your own. The rule-set tells ChatGPT the method it has to use to be able to control our computer or other devices, for example: if we ask TalkGPT to create a file on our desktop, that would be forwarded to ChatGPT, which would respond according to the rule-set (if you are using our rule-set it would respond with COMmand-(the command to be executed in CMD), our program will execute everything after "COMmand-").

**HOW TO SETUP RULE-SET AND CONVERSATION ID**
1. Log into ChatGPT using google on the ChatGPT account you are going to be using
2. Copy and Paste the prebuilt Rule-set into the ChatGPT prompt and send it. (the rule-set is inside of the main github repo/your project folder)
3. Wait for it to respond
4. Once ChatGPT has responded, refresh the website and navigate to the chat you just created using the side bar.
5. in the URL at the top of the page, you should see something like this: "https://chat.openai.com/chat/0e8147a7-609b-4b4d-9567-714aa2c3d032" copy everything after https://chat.openai.com/chat/, which would look like this "0e8147a7-609b-4b4d-9567-714aa2c3d032" and use that as your ChatGPT Conversation ID.

And that's it, after entering everything into the program it should work fine, (please note that you have to enter your ChatGPT affiliated account First and then after that it will prompt you for the next email)
Have Fun!

## Basic Usage

Our bot supports anything that ChatGPT can do, out of the box, without any modifications. and even adds a couple of other features that I think other ChatGPT based Voice assistants should use as well, like system-wide control web automation, and even system app launching and searching.

Previous experiments made by Youtubers and Redditers showed that ChatGPT can be used as a web-browser, and even a command line simulator. So I decided to take it to another level, you can control functions of your computer by using your voice and ask it to execute commands to do something specific like modify a registry or create a file.
to access these things all you have to do is ask:

create a file in CMD > "hey hal can you create a file on my desktop named file.txt using command prompt?"
create and run a python script that plays a tone out of the speaker of your computer > "hey hal can you play a tone out of my speakers using python?"
open a web browser to a Russian news website > "hey hal can you open a russian news website online?"
search locally on your computer for Microsoft mail > "hey hal can you search locally for a program called mail?"

experiment with it and have fun!
(note: emails are not currently supported, we are trying to fix the issue as fast as possible)