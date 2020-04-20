# Running a POA node on Catalyst in Depth Guide

This is a simplified and visually explained guide for running a node. If you feel confident with installing software and running commands through command prompt please find the the general guide here:

[Run a POA node on Windows](https://github.com/catalyst-network/Catalyst/wiki/Run-a-POA-node-on-Windows)

## Step 1: Software installation. 

To begin this process there are three pieces of software that must be installed these are:

* .Net Framework
* Rust 
* MongoDB

We will go through these in turn.

Firstly however we must explain some of the tool we will be using to install the pieces of software. The main componants of all three software will be installed like any other software. However some elements will be added 

### Step 1A: Installing .Net

.Net is installed through the link:

[.Net Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/thank-you/sdk-3.1.201-windows-x64-installer).

This link should automatically download the SDK needed. If it does not please click the link in the below photo. 

[ADD PHOTO OF SDK LANDING PAGE - link img-1] 

This can generally be done by double clicking the software on the bottom bar which should look like:

[Add photo of .net download - link img-2]

Running this software should bring up a screen like: 

[ADD PHOTO OF START SCREEN FOR DOTNET - link img-3] 

Proceed through the steps indicated in the the software installation. The installation may at points ask for permission to allow the app to make changes to your computer, if this happens select the yes option. Once the installation is complete select the close option.

### Step 1B: Installing Rust

The download for Rust can be found at the link: 

Firstly we must install the C++ build tools for Visual Studion. To do this click on the link: 

[Build tools for visual studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019) 

[Rust Download for Windows)(https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe)

This should automatically begin the download of rust. If this does not work use this link: 

[Install Rust](https://www.rust-lang.org/tools/install)

Then select the `Download Rustup-init.exe (64-bit)`

Once the download has completed run the downloaded installation package. This will open your command prompt. 

### Step 1C: Installing MongoDB
