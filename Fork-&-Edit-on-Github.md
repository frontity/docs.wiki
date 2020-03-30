With this workflow you can create like a copy (called a `fork`) of the [`gitbook-docs`](https://github.com/frontity/gitbook-docs/) under your profile. This `fork` under your profile is connected to the official repo so all the changes you do this fork can be used to create a Pull Request to the official repo

## 1. Create a `fork`

From the [official documentation repository](https://github.com/frontity/gitbook-docs/) click the **Fork** button.

![create-fork](img/fork-edit-github/create-fork.png)

After the fork process is completed you'll see the fork under your github profile

![fork](img/fork-edit-github/fork.png)


## 2. Open the document in the online file editor

In the upper right corner of the file view, click the button with the pencil icon, to open the file editor.

![github-edit-button](img/github-edit-button.png)

## 3. Make your changes in the "Edit file" tab

On the Edit file tab, make any changes you want to make to the file.

![github-edit-tab](img/github-edit-tab-1.png)

> You can preview your changes by clicking "Preview changes". Take into account that the final style will be given by gitbook but it will use the content and markup set in the file.


## 4. Propose File Change

At the bottom of the page, type a short, meaningful commit message that describes the change, or changes, that you made to the file (For example → `Removed unnecesary characters`).

![propose-file-change](img/propose-file-change-1.png)


Click **"Propose file change"**.

> You'll also see a message like this...
> `You’re editing a file in a project you don’t have write access to. We've create a fork of this project for you to commit your proposed changes to...`
> Don't worry too much about this message. It's just informing you about all the things that are being done automatically in the background so you can create a Pull Request to suggest your changes.


## 5. Create Pull Request

Once you click the *"Propose file change"* you'll be redirected to the *"Comparing changes*" page. You can see here the detail of the changes you've done compared to the original document

![create-pull-request](img/create-pull-request-1.png)

Click the button **"Create pull request"** that appears besides the text _Discuss and review the changes in this comparison with others_

You'll get this other view

![create-pull-request-detail](img/create-pull-request-detail.png)

Here you can change the title of the pull request (`Removed unnecesary characters` in our example) and add any comments regarding your changes, but usually you can just click the _Create pull request_ button.

So... click on **"Create pull request"**

----

🎉 Boom! Pull requested created. Now the ball is in our court.

![pull-request](img/pull-request.png)

We will either accept your changes and merge them with the final version or, if we want to discuss the changes, will start a conversation about them on the Pull Request.


