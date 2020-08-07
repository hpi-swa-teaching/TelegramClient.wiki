# Architecture Overview
We aimed a MVVM architecture, requiring that there are no references from models to the view layer. Also all of our service classes are only referenced from the core project, seperating them cleanly from any ui concerns.

Please take a look at our detailed architecture model:
![Architecture](files/architectudawre.png)