   * [Introduction](#introduction)
      * [System Design](#system-design)
         * [The Frontend](#the-frontend)
         * [Scenarios](#scenarios)
         * [The Backend](#the-backend)
   * [Deployment of EZSetup](#deployment-of-ezsetup)
      * [Basic Requirements](#basic-requirements)
      * [Deployment of the Database Server](#deployment-of-the-database-server)
      * [Deployment of the Application Server](#deployment-of-the-application-server)
      * [Access to EZSetup](#access-to-ezsetup)
   * [Login](#login)
   * [Labs](#labs)
      * [Creating a New Lab](#creating-a-new-lab)
      * [Managing an Existing Lab](#managing-an-existing-lab)
         * [Deployment on OpenStack](#deployment-on-openstack)
   * [Scenarios](#scenarios-1)
      * [New Scenario](#new-scenario)
         * [Canvas](#canvas)
         * [Tools](#tools)
            * [Select](#select)
            * [Instance](#instance)
            * [Router](#router)
            * [Network](#network)
            * [Link](#link)
         * [Properties](#properties)
            * [Instance Properties](#instance-properties)
            * [Router Properties](#router-properties)
            * [Network Properties](#network-properties)
            * [Link Properties](#link-properties)
         * [Publishing Information](#publishing-information)
      * [Edit Existing Scenario](#edit-existing-scenario)
      * [Import / Export Scenario](#import--export-scenario)
   * [Users](#users)
   * [Workspace](#workspace)
      * [Instance / Router Properties](#instance--router-properties)
      * [Network Properties](#network-properties-1)
      * [Link Properties](#link-properties-1)
   * [Acknowledgements](#acknowledgements)


# Introduction

EZSetup is a novel Web application capable of creating a variety of user-defined security and networking practice environments (e.g., labs and competition scenarios) in one or more computing clouds (e.g., OpenStack).  Distinct from previous cloud-based solutions, EZSetup does not rely on a particular cloud platform or technology.  It can interact with multiple clouds and instantiate virtual environments for security and other practices within them simultaneously, making EZSetup flexible and scalable. EZSetup provides a Web user interface for practice designers to visually create a practice scenario by dragging and dropping icons and the links between them, and it separates the Web interface for practice designers—the admin panel—from the one for practice executors—the user panel.  By doing so, EZSetup allows for customization and significantly reduces overhead in creating and using practice environments.  Completely spared from the complexity in creating practice environments, end users can jump right in and fully concentrate on practice.

EZSetup is among the latest in cloud-based platforms, a new trend in virtualization wherein complex networks and labs can be created at scale using public or private cloud resources.  One way EZSetup is unique is that it supports not only private clouds but also public clouds, which is not available in other security practice tools and systems.  In addition, the capability of working with multiple clouds and on-demand lab creation and server auto-configuration features make it highly flexible and scalable.

EZSetup was proposed by Yanyan Li, Dung Nguyen, and Mengjun Xie, Ph.D., in a paper published in the Proceedings of the 18th ACM Annual Conference on Information Technology Education (SIGITE'17).  The full paper can be accessed at https://mengjunxie.org/papers/SIGITE_2017.pdf (DOI 10.1145/3125659.3125699). Please refer to the paper for the design detail of EZSetup. The goal of EZSetup is to provide an easy and user-friendly mechanism to create virtual environments for security and networking practices on demand and at scale.  EZSetup can be applied to both academic curriculum (e.g., security labs) and extracurricular activities (e.g., cyber defense competitions).  EZSetup aims to further lower the barriers in promoting hands-on security practices and help address projected shortages of cybersecurity professionals.

The latest online version of this guide is hosted at https://github.com/ezsetup/ezsetup/wiki/User-Guide
## System Design

EZSetup is a Web application consisting of a frontend (user interface (UI)) and a backend. It can be deployed on a physical or virtual Web server.  In order to use EZSetup to create a virtual environment in a computing cloud (e.g., an OpenStack cloud), a user is required to have access to the target cloud and have all necessary cloud resources (such as computing, networking, and storage resources) for the environment.


### The Frontend

The frontend UI contains two different types of webpages: the admin panel and the user panel. The admin panel is for EZSetup manager and lab managers where they can manage users and labs. Several components are used in the admin panel including scenario designer, deployment management, and lab management.  The scenario designer component helps a lab manager design lab scenarios through a visualization UI (i.e., via drag and drop on a canvas). The deployment management UI helps deploy labs onto a cloud by providing a webpage for deployment parameters and interacting with the specified cloud. The lab management UI receives network and server status information from the target cloud and displays the status of each created slice in EZSetup.  A slice is a collection of resources dedicated to a user in a lab. The number of slices in a lab depends on the number of user accounts that need to access that lab.

EZSetup also provides a user panel that only provides the information necessary for conducting a lab to shield users from the burden of lab management. Two main components—the lab listing and the lab viewer—are included in the user panel.  The lab listing displays all active labs deployed for that user. The user can see the lab's network topology as well as detailed network and server information through the lab viewer.

### Scenarios

Scenarios are explained in further detail later in the guide; however, as a brief introduction, they describe different types of security exercises such as labs and competitions.  A scenario consists of a scenario template file describing necessary networking and computing resources and several server configuration files specifying the software packages to be installed and the system settings to be applied.  Scenario creation and customization are supported through EZSetup's Web GUI to cater to the needs of different users and to encourage creation of new scenarios.

### The Backend

The main function of the backend is to parse the input specified on the admin panel by a lab manager and to interact with the target cloud through specific cloud API to instantiate the scenario(s) in the cloud.  The backend consists of three types of modules:  a command parser, environment builders, and a server configurator.

The command parser can not only select an appropriate environment builder based on the specified cloud provider (e.g., OpenStack or Amazon AWS) but also reconstruct the scenario template based on the given number of users or teams (slices) so that the reconstructed scenario template defines all the resources required by users or teams.  Essentially, a scenario template created on EZSetup Web GUI only includes the resources needed for one slice.  The total resources needed are calculated by the command parser based on the slice information provided by a lab manager.

An environment builder generates the required networks and VM instances for the specified scenario.  Several environment builders are provided in EZSetup, each responsible for interacting with one particular cloud; for example, there is one builder for OpenStack (main target) and one for Amazon AWS (still under development). Thus, they enable EZSetup to support multiple clouds. A separate session is created and maintained for each lab deployment request, making multiple simultaneous deployments possible.  To fulfill a deployment request, one environment builder needs to employ at least three types of APIs provided by a cloud:  identity API, network API, and compute API.  The identity API is needed because the initiator's identity must be verified before resources are granted. The network and compute APIs are for requesting the networking and computing resources from the cloud.

The server configurator is mainly used to set up servers based on the specified configuration, e.g., installing a software package or adjusting an application or system setting. An SQL database is internally employed in the backend to bookkeep user and system information including user and manager account information and lab settings.

# Deployment of EZSetup

EZSetup is deployed in two parts:  a database server and an application server.  These two servers can be housed in the same computer (either a physical computer or a virtual machine) or in two computers. Basic knowledge of and experience with [Linux operating systems](https://en.wikipedia.org/wiki/Linux), in particular the command line interface and [Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell) (SSH) are assumed for EZSetup deployment.

If you use Windows OS for deployment and do not have an SSH client, you can download PuTTY at https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html. The easiest way to install it is to download the appropriate installer in the green "Package files" box. If you are not sure whether your operating system is 32- or 64-bit, Western Digital has a succinct [guide](https://support.wdc.com/knowledgebase/answer.aspx?ID=9405) to help you find that information for different versions of Windows.

## Basic Requirements

Both application server and database server for EZSetup have to run on a Linux distribution. The Linux distribution you choose has to be capable of running [Docker](https://en.wikipedia.org/wiki/Docker_(software)) Community Edition. The Docker team maintains a [list of downloads](https://store.docker.com/search?offering=community&operating_system=linux&q=&type=edition) separated by distribution. You can click on each to see installation instructions and basic prerequisites. As of November 2017, the following distributions support Docker.

* **Fedora:**  24, 25 (both 64-bit)

* **CentOS:**  any currently maintained version (archived versions not supported)

* **Ubuntu:**  Zesty 17.04 (LTS), Yakkety 16.10, Xenial 16.04 (LTS), Trusty 14.04 (LTS) (all 64-bit)

* **Debian:**  Stretch (stable) / Raspian Stretch, Jessie 8.0 (LTS) / Raspian Jessie, Wheezy 7.7 (LTS) (all 64-bit)

The EZSetup development team currently uses and tests EZSetup on 64-bit **Ubuntu 16.04 (LTS)**, which you can download from Ubuntu's official download sites. 

## Deployment of the Database Server

1. Install your preferred Linux distribution on either a physical or virtual machine (VM). Here 64-bit Ubuntu 16.04 LTS is used as the reference OS. The machine for the database server is required to have network access to both the application server and the computing cloud on which the labs are deployed. Note that the VM for the database server may run in the cloud used for the labs.

2. Log in to the server via its console interface or via SSH.

3. Install [Docker Community Edition](https://store.docker.com/search?offering=community&type=edition). 

4. Add the following lines to your ~/.env file:
```bash
POSTGRES_USER=ezsetup
POSTGRES_PASSWORD=*[your database password]*
PGDATA=/var/lib/postgresql/data/pgdata
export POSTGRES_USER
export POSTGRES_PASSWORD
export PGDATA
```

5. Start the database:

```bash
source ~/.env
sudo docker run -d -p 5432:5432 --name ezsetup_pg --restart=unless-stopped -e POSTGRES_USER=${POSTGRES_USER} -e POSTGRES_PASSWORD=${POSTGRES_PASSWORD} -e PGDATA=${PGDATA} -v $(/bin/pwd)/pgdata:${PGDATA} ezsetup/pg:latest 
```

6. If there is a firewall in place, inbound traffic on port 5432 has to be allowed for communications to Postgresql

## Deployment of the Application Server

The deployment of application server is a little more complicated. The server hosts 4 Docker containers for the proxy server, the frontend, the backend APIs, and the background worker. Docker Compose is needed to allow the 4 containers to run together.

1. Install your preferred Linux distribution on either a physical or virtual machine (VM). Here 64-bit Ubuntu 16.04 LTS is used as the reference OS. The machine for the application server is required to have network access to both the database server and the computing cloud on which the labs are deployed. Note that the VM for the application server may run in the cloud used for the labs.

2. Log in to the server via its console interface or via SSH.

3. Install [Docker Community Edition](https://store.docker.com/search?offering=community&operating_system=linux&q=&type=edition) and [Docker Compose](https://docs.docker.com/compose/install/).  

4. Add the following lines to your ~/.env file:

```bash
POSTGRES_USER=ezsetup
POSTGRES_PASSWORD=*[your database password]*
POSTGRES_HOST=*[your database server’s IP address]*
EZSETUP_ROOT_EMAIL=*[your defined EZSetUp root email address]*
EZSETUP_ROOT_USER=*[your defined EZSetUp root user]*
EZSETUP_ROOT_PASSWORD=*[your defined EZSetUp root password]*

export POSTGRES_USER
export POSTGRES_PASSWORD
export POSTGRES_HOST
export EZSETUP_ROOT_EMAIL
export EZSETUP_ROOT_USER
export EZSETUP_ROOT_PASSWORD
```

5. Copy content of this [file](https://raw.githubusercontent.com/ezsetup/deployment/master/docker-compose.yml) to `docker-compose.yml`, and this [file](https://raw.githubusercontent.com/ezsetup/deployment/master/up-services.sh) to `up-services.sh` then start the docker-compose:
```bash
bash up-services.sh all
```

6. If there is a firewall in place, inbound and outbound TCP traffic on ports 80, 443, and 5002 has to be allowed for communications with other computers for HTTP, HTTPS, and EZSetup, respectively.

## Access to EZSetup

You now can access EZSetup through a Web browser by entering the assigned public IP address for EZSetup application (the same one you used for SSH) in the URL bar.

# Login

1. Open a Web browser and navigate to your EZSetup login page.  If you do not know the URL, ask your EZSetup administrator.

2. Enter your user account and password.  Click "Sign In."

![EZSetup login screen](image_1.png)

Depending on your privileges, you may see one or more tabs of "**Labs**," "**Scenarios**," "**Users**," and "**Workspace**.”

![List of tabs](image_2.png)

For example, the user ```root@uarl.edu``` shown in the above screenshot is an EZSetup Manager and has permissions to manage labs, scenarios, and other users but does not have any workspace.  The "Workspace" tab only shows up for those users who have been assigned one or multiple labs.

# Labs

This tab is used to create and maintain labs.  Each lab should be built from a **scenario** and provided to one or multiple **users**.  Labs allowed to be managed are listed numerically. A lab can be in one of the following states: Active, Not deployed; and such information is shown in the "Status" column. Labs that are "Active" can be destroyed and labs that are "Not deployed" can be deployed.

![The Lab tab](image_3.png)

## Creating a New Lab

A new lab can be created by clicking the "Create Lab" button.

![Create lab button](image_4.png)

A screenshot of the lab creation page is shown below.

![Lab creation page](image_5.png)

The "Name" and "Description" fields determine how the lab appears in the lab list upon creation. They are also visible to the users to whom they are assigned.  "Scenario type" is a dropdown list filled with the scenarios that were created either by you or by others who had made the scenarios public. You may click "Create Scenario" button to create a new scenario. Refer to [Scenarios](#scenarios-1) for more detail about how to create and manage scenarios.

When you finish setting the name, description, and scenario type, click the green "CREATE" button at the bottom of the page.

## Managing an Existing Lab

To manage an "Active" lab you have created or are allowed to manage, click the "Manage" button to the right of its name in the lab list. Then you can see all active slices for the lab and you can destroy them to release the resources by clicking "DESTROY" button. Note that destroy operation is non-revocable. You must be very careful in performing destroy operation.

![Manage lab button](image_7.png)

To manage a "Not deployed" lab, you will see the deployment page by clicking "Deploy" button, where you can set the users to whom the lab will be assigned and specify the detail for deploying the lab.

![Lab deployment page](image_8.png)

"Assign to" search field is used to specify the users for the lab. To assign the lab to a user, enter the user's full or partial name or his/her email address into the search field, which will bring up a list of users whose names or email addresses match the search.

![How to search and assign user](image_9.png)

Press enter key or left click the mouse/touchpad to the suggestion, which adds the user in the list, or clear the search field and start a new search.

Continue to add users in the same manner until all the users are added.

Note that user search returns all the records that match the search string. For example, search for "ualr.edu" will return all users with email address at ualr.edu, as shown in the following screenshot.

![Search for multiple users at once](image_12.png)

Once finishing adding users, it is the time to specify deployment details. The first thing is to select the type of "Cloud provider". Currently, OpenStack is the only type of cloud technology EZSetup fully supports. The OpenStack release should be recent. EZSetup has been tested with "Newton" release.

### Deployment on OpenStack

When "OpenStack" is selected as "Cloud provider," "AuthURL" will be pre-filled with ```http://keystone.maas:5000/v2.0```. You may need to change it to match your OpenStack setting. To find the appropriate URL for authentication, log into your OpenStack account and select **Project › API Access** in the lefthand menu.  When the "API Access" page loads, your AuthURL is listed next to the **Identity** service, which is illustrated in the following screenshot.

![Locating Openstack authentication URL](image_14.png)

For "Credentials" fields in the lab deployment page, enter your OpenStack username and password. For "Project" field, enter the name of the project in which the virtual environments for the lab will be created.

![Entering Openstack credentials for deployment](image_15.png)

To locate a project to which you have access in the OpenStack dashboard, check either **Identity › Projects** in the lefthand menu or the dropdown menu at the top-left of the page. You need to make sure the project you choose has sufficient resources for creating all lab slices (one lab slice is the lab environment for one user).

![Locating an Openstack project from Identity menu](image_16.png)

![Locating an Openstack project from dropdown menu](image_17.png)

After all fields are specified correctly, click green "DEPLOY" button. Then, you will see a loading page showing one or multiple slices for the lab being created.

![Lab slices deploying page](image_18.png)

After all slices are successfully deployed on OpenStack, the slices are shown active. A red "DESTROY" button will be available. You can use the destroy button to delete all the slices to free cloud resources once the lab is completed.

![Successfully deployed lab](image_26.png)


# Scenarios

The Scenarios tab is used to create and maintain scenarios, which are lab templates. All scenarios that you are allowed to edit (either created by you or shared by others) are listed in this tab. You can edit any one of them or add a new one.

![Scenario tab overview](image_27.png)

A sample scenario is given in the screenshot below, which represents two networks (a network illustrated as a cloud) connected by a router. The left network is a local area network (LAN) connecting two computers (also called instances) labeled as Alice and Bob. The right network is a wide area network (WAN) with one instance Charles.

![A sample scenario with two networks](image_28.png) 

## New Scenario

To create a new scenario, click the "Create Scenario" button at the top right of the Scenarios tab.

![Create scenario button](image_29.png)

The scenario creation page will be displayed with title "Untitled Scenario" at the top left of the page.

![Scenario creation page](image_30.png)

Right below the scenario title are the buttons for tools (building blocks of a network topology) and for import, export, and create functions. The canvas for visually constructing a network topology of a scenario is right below those buttons. The right pane is for editing and displaying properties and options for the element being selected on the canvas. The screenshot below shows what the page looks like after adding a simple topology.

![A sample scenario](image_31.png)

### Canvas

The canvas is the large middle area on the scenario creation page and it visually represents the scenario's network topology.

![The canvas](image_32.png)

Hovering over an item on the canvas will highlight it with an aqua-colored glow:


### Tools

Tools are used to creating and modifying the network topology on the canvas. First clicking a tool button (e.g., Instance) and then clicking on the canvas will place one tool on the canvas except for "Select" tool.

![The tool box](image_34.png)

#### Select

The "Select" tool is special. It allows you to select an item you have placed on the canvas.

#### Instance

The "Instance" tool allows you to place instances (i.e., VMs) on the canvas. An instance represents a computer in the scenario and can be set up with a specific operating system and functionality (see "Properties" below).

![Instances on the canvas](image_35.png)

#### Router

The "Router" tool allows you to place routers on the canvas. Routers connect different networks.

![Routers on the canvas](image_36.png)

#### Network

The "Network" tool allows you to place networks onto the canvas. Networks connect individual instances and routers to one another. All links within a network have IP addresses that fall in the address range specified by its CIDR property. 

![Networks on the canvas](image_37.png)

#### Link

The "Link" tool allows you to place a links between an instance and a network or between a router and a network. Two items cannot be connected by more than one link. A link is associated with an IPv4 address, which is the IP address assigned to the linked instance or router. To place a link, click the item at one end and then click the item at the other end. 

![Links on the canvas](image_38.png)

### Properties

The properties pane contains information about the currently selected item on the canvas and allows you to edit its properties.

![Properties pane](image_40.png)

#### Instance Properties

Instance properties include name, image, and available configuration options.

![Instance properties](image_41.png)

"Name" is used to distinguish instances from one another. An instance's name is displayed right below the instance on canvas. Instances should have different and meaningful names. "Image" is the name of the VM image to boot the instance. The name of the image must be exactly the same as in OpenStack. "Flavor" basically defines how much resource the instance will be using. "Enable password authentication" generates a random password for the instance's default account. If this box is unchecked, the password will be set to the default based on the instance's operating system.  "noVNC" provides a Web-based GUI, which is accessible via a link in the instance's properties after the lab is successfully deployed. Leaving "noVNC" box unchecked forces the user to connect via SSH.

#### Router Properties

A router's properties include name and options to enable password authentication and noVNC based access.

![Router properties](image_40.png)

Router properties are basically the same as instance properties.

#### Network Properties

Network properties include name and CIDR configuration.

![Network properties](image_43.png)

"CIDR" specifies the range of IP addresses for the network.  (See [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_notation) on Wikipedia for more information.)

#### Link Properties

Link Properties contain "IP address" and "Allowed address pairs". As a link connects an instance or a router to a network, a link's IP address is either the IP address for the connected instance or the IP address for the connected router. A link's IP address must fall in the range specified by its network's CIDR property.

"Allowed address pairs" is a feature in Openstack for allowing IP forwarding. To see more about allowd address pairs, consult Openstack document about [allowed address pairs](https://specs.openstack.org/openstack/neutron-specs/specs/api/allowed_address_pairs.html)

![Link properties](image_44.png)

### Scenario Information

The name and description assigned at the bottom of the page determine how the scenario appears in the scenario list upon publication.  The name will also show up in the list of available scenarios when creating a lab.  "Publicly available" option allows other lab administrators—users with lab permissions—to create labs based on the scenario. This option may be selected or revoked at any time.

Security group rules decide which incoming/outcoming trafic is permitted in a Openstack security group. To see the syntax for defining a rule, click on the tooltip.

![Security group tooltip](image_sec_group_tooltip.png)

![Scenario information](image_45.png)

## Edit Existing Scenario

To edit an existing scenario, click on its corresponding "Edit" button in the scenario list.

![Edit scenario button](image_46.png)

## Import / Export Scenario

You may want to export a scenario to a local file and import it back later or send the scenario to other users. EZSetup supports exporting a scenario to a JSON file, as well as importing a JSON-based scenario file.

To export a scenario, click "Edit" for an existing scenario, then click "Export" button. You may change the name and location for the exported scenario file.
![Export a scenario](image_export_scenario.png)

To import a scenario, go to the Scenarios tab and click the "Import Scenario" button. A file browser will appear to let you locate the scenario file in your local computer. Then you have two options: further editing it, or simply clicking the "Create" button to import it.
![Import a scenario](image_import_scenario.png)



# Users

Users tab displays all the users you have added.

![Users list](image_48.png)

To create a new user, click the "Create User" button at the top right of the page.

![Create user button](image_49.png)

The screenshot of Create User page is shown below.

![New user page](image_50.png)

Enter the user's information and select the permissions assigned to the user.  "Labs management" allows a user to create and manage labs, "Scenarios management" to create and edit scenarios, and "Users management" to add users.

![Avalable permissions](image_51.png)

Once user information is filled out, click the "SUBMIT" button to add the user, who will then be shown in the list of users.

![Newly created user](image_52.png)

A lab administrator may have all four tabs if all permissions are granted to him or her. To create a standard user (such as a student) who is expected to only conduct a lab or labs, only fill out the user information fields (i.e., Full name, Email address, and Password) and do NOT assign any permission.

![Creating a standard user with no special permission](image_53.png)

For example, the administrator Stephanie has all four tabs: Labs, Scenarios, Users, and Workspace,

![Tabs available for an administrator user (e.g., instructor)](image_54.png)

while the standard user Rob only has a single tab for his workspace.

![Tabs available for a standard user (e.g., student)](image_55.png)

# Workspace

The Workspace tab shows all the labs that have been assigned to a user. More specifically, it shows a list of the lab slices that have been assigned to that user.

![Workspace tab overview](image_56.png)

You can click the blue "View" button next to the lab's name to view its live setting, which mirrors the scenario on which the lab is based.

![Topology view](image_57.png)

You can click an item: instance, router, network, or link, to view its properties.

![Properties pane](image_59.png)

## Instance / Router Properties

Instances and routers share the same properties:  name, public IP address, VNC access link, password, and status.

![Instance/router properties](image_59.png)

"Name" shows the name of the selected instance or router. "Public IP" is the IP address that you can use to access the VM instance directly via SSH. "VNC" provides the link to open the instance's or router's Web-based GUI. This option will not be available if the "noVNC" option for the instance or router is not selected in its scenario.

![noVNC login window screenshot](image_60.png)

![noVNC window screenshot after login](image_61.png)

"Password" is the password you use to access the instance or router through either VNC or SSH. To display it, click the "Show" button next to the "Password" label

![Hidden instance password](image_62.png)			![Show instance password](image_63.png)

"Status" indicates whether the instance or router is active and thus can be accessed.

## Network Properties

Network properties include name and CIDR notation.

![Network properties](image_64.png)

"Name" distinguishes networks from one another.  "CIDR" shows the CIDR notation for the range of IP addresses that the network covers.

## Link Properties

A link only has a single property:  its IP address.

![Link properties](image_65.png)

Note that this is the IP address of the instance or router the link is associated with.

# Acknowledgements

Development of EZSetup was supported in part by the National Science Foundation (Grant Numbers: 1338102 and 1623628), National Security Agency (Grant Number: H98230-17-1-0273), and Amazon with an AWS in Education Research grant. Development of EZSetup also used the Chameleon testbed supported by the National Science Foundation.
