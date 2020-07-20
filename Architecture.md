# Architecture Overview
We aimed for a MVVM architecture, requiring that there are no references from models to the view layer. Also all of our service classes are only referenced from the core project, seperating them cleanly from any ui concerns.
![Architecture](https://i.ibb.co/StvyDT7/architecture.png)