### What is Mercury2?

Thank you for your interest in Mercury2! Simply stated, Mercury2 is a small suite of applications (mostly Python) designed around the idea of providing ground station operators with a way to provide controlled, automatic access to their ground station hardware. Once completed, it will allow users (either internal or external, depending on the configuration) to schedule access on a ground station using an easy to use web interface (the UI). When a reservation begins the hardware manager component (the HWM) will automatically configure the ground station's hardware and set up control and data sockets. During the reservation, the user will be able to use the UI to view a real-time stream of ground station telemetry and send commands to their reserved hardware devices using procedurally generated forms. The architecture will be explained in greater detail in following sections.

#### Important! The Current State of Mercury2

Mercury2 is currently in a pre-release alpha state and is undergoing active development. Currently, only the hardware manager component is complete with small python scripts providing the functionality that will eventually be provided by the user interface such as schedule generation and user command permission management. As a result, we do not recommended using Mercury2 in a production ground station until the user interface is completed (sometime this summer). However, if you're interested in possibly deploying Mercury2 on your station or helping with the development effort we recommend installing and experimenting with the developer version.

### How It Works

At its core Mercury2 consists of two main components, the user interface (_the UI_) and the hardware manager (_the HWM_), which work together to provide scheduled access to the ground station. The figure below illustrates what a typical Mercury2 setup looks like. Descriptions of each component are provided below the illustration.

**The User Interface**
The user interface is responsible for providing users and ground station operators with 

**The Hardware Manager**

** 

_Note: As stated above, currently only the HWM component is functional with the functionality of the UI being provided by a series of small scripts._

#### Data Pipelines

#### Hardware Drivers