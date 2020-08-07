# Architecture Overview
We aimed a MVVM architecture, requiring that there are no references from models to the view layer. Also all of our service classes are only referenced from the core project, seperating them cleanly from any ui concerns.
Our architecture consists of three main components: UI, core and the TelegramClient.

Please take a look at our detailed architecture model:
![Architecture](https://i.ibb.co/StvyDT7/architecture.png)