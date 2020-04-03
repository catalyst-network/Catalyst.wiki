# How to run a POA node on MacOS

**NOTE**: 

If at any point you have issues please check our FAQ which we will be constantly updating: [FAQ](https://github.com/catalyst-network/Catalyst/wiki/FAQ)

If the answers can not be found there then feel free to add a new issue to the repository here: [Issues](https://github.com/catalyst-network/Catalyst/issues) and one of our team members or members of the community will be able to assist you. 

#### 1. Install .Net

Catalyst.Node works with .Net Core v3.1. You'll need to have the .Net SDK installed. 

If you don't have .Net Core installed you can follow the instructions below.

- [macOS](https://dotnet.microsoft.com/download?initial-os=macos)

#### 2. Install the Rust Toolchain

In order to be able to build the solution, you will need to ensure that the [Rust](https://www.rust-lang.org/) toolchain is correctly installed on you machine.


Download and install `msbuild prebuild tasks` from [Rust](https://www.rust-lang.org/). MsBuild will then compile the Bulletproof library when you try to build the project.

Then, make sure you install Rust using the rustup tool:

`curl https://sh.rustup.rs -sSf | sh`

If `rustc --version` fails, restart your console to ensure changes to `PATH` have taken effect.

Refer to the Rust cryptography library [repository](https://github.com/catalyst-network/Catalyst-rs) for docs. If you have issues with this part of the installation, please raise them there.

#### Then

Nightly mode must now be installed and enabled by: 

`rustup toolchain install nightly`

and then:

`rustup default nightly`

#### 3. Install Snappy for rocksdb
Snappy must be installed for MacOS opperating sytems 


For MacOS you must first install brew following if not already installed using the instructions at: 
`https://brew.sh/`

Then: 

`brew install snappy`


#### 4. Create a self signed certificate

You must now create a Self Signed Certificate the instructions for which are found here:

[Create a Self Signed Certificate](https://github.com/catalyst-network/Catalyst.Node/wiki/Create-a-Self-Signed-Certificate)

#### 5. Install MongoDB
Instructions to install MongoDB can be found [here](https://docs.mongodb.com/manual/administration/install-community/) for each operating system. 

#### 6. Clone the repository

To clone the repository it is assumed you have Git installed.
If you do not, then follow the [Git install instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).


To clone the Catalyst repository use the command:

`git clone https://github.com/catalyst-network/Catalyst.git`


Then navigate into the repository:

`cd Catalyst`

Install the dependencies using the command: 

`git submodule update --init --recursive --force`



#### 7. Build the solution

Navigate to the `src` folder:

`cd src`



In the `src` folder build the solution:

`dotnet build Catalyst.sln`

#### 8. Run the node 

To run the node change to: 

`cd Catalyst.Node.POA.CE`

Then use the command 

`dotnet run`



### Configuring the node

Once the above steps have been completed the node must be manually configured following:

[How to configure a Catalyst POA node](https://github.com/catalyst-network/Catalyst/wiki/Configuring-a-Catalyst-POA-Node)
