### What is Mercury2?

Thank you for your interest in Mercury2! Simply stated, Mercury2 is a small suite of applications (mostly Python) designed to automate ground station operations. Once completed, Mercury2 will allow users to schedule access on a ground station using an easy to use web interface (the UI). Then, whenever a scheduled reservation begins, the hardware manager application (the HWM) will automatically configure the reserved hardware and set up the control and data sockets that the operator uses to interact with the ground station. During a reservation the operator will be able to use the UI to view a real-time stream of ground station telemetry and send commands to their reserved hardware devices using procedurally generated forms. The architecture and operation of Mercury2 will be explained in greater detail in following sections.

#### Important! The Current State of Mercury2

Mercury2 is currently in a pre-release alpha state and is undergoing active development. Currently, only the hardware manager component is complete with small python scripts providing the functionality that will eventually be provided by the user interface such as schedule generation and user command permission management. As a result, we do not recommended using Mercury2 in a production ground station until the user interface is completed (sometime this summer). However, if you're interested in possibly deploying Mercury2 on your station in the future or helping with the development effort we recommend installing and experimenting with the developer version.

### How It Works

At its core Mercury2 consists of two main components, the user interface (_the UI_) and the hardware manager (_the HWM_), which work together to control the ground station. The figure below illustrates what a typical Mercury2 setup may look like.

![Mercury2 high level architecture](http://i.imgur.com/yjD3oKj.png)

A high level overview of a typical Mercury2 setup.

The important thing to note about the figure above is that Mercury2 allows for multiple HWM instances to be managed by a single UI instance. This is useful for distributed ground stations. Although the ground station setup is easier if the UI server and HWM hosts are on the same local network or virtual LAN, it is not required (for ground stations spread out over large geographic areas).

**The User Interface**
The user interface is responsible for providing users and ground station operators with 

**The Hardware Manager**

** 

_Note: As stated above, currently only the HWM component is functional with the functionality of the UI being provided by a series of small scripts._

#### Data Pipelines

#### Hardware Drivers