## Setup for New Project

1. Create a new project in Unity.

2. Check the ‘Connect to Unity Cloud’ and ‘Use Unity Version Control’ boxes. Choose your organization in the ‘Unity Cloud Organization’ dropdown menu. Choose the location of the project in your local PC in the ‘Location’ text box.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/1.png?raw=true)

3. Go to Window > Package Manager > Packages: Unity Registry. Make sure to have the ‘Version Control’ installed on your project.

4. Click ‘Check in Changes’ to commit any changes to the project in the version control.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/2.png?raw=true)

***
## Setup for Existing Project

1. Open your existing project.
2. Go to Window > Package Manager > Packages: Unity Registry. Make sure to have the ‘Version Control’ installed on your project.
3. Open Unity Version Control window by going to Window > Unity Version Control. 
4. Click 'Create workspace', fill in the details and create accordingly.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/8.png)

***
## How to Open Project from Version Control

1. Open Unity Hub
2. Click Add > Add remote project.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/9.png)

3. Choose the project you want to install on your local PC and choose your location for the project on your local PC.

4. You may open and use the project as usual after having the project installed on your local PC.

***
## Best Practice for Collaborative Project with Teammate

1. The main project is called the main branch.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/3.png?raw=true)

2. If you are working with your teammate on the same project, it is best to create a child branch for each of the teammates. For example, if there are 3 teammates, create 3 child branches for each teammate to work on separately. Creating a child branch means whatever files that exist in the main branch will exist in the child branch.

> [!NOTE] 
> Reasons:
> - Each teammate can undo/redo their work separately without affecting other teammates' progress.
> - The error in individual progress won’t affect the main branch (main workspace). 
> - This can reduce the probability of getting more and more errors when working on different parts of the projects individually.

3. To create a child branch from the main branch, right-click on the /main. Select ‘Create child branch’.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/4.png?raw=true)

4. This window will pop up. Fill in the new branch’s details. Pay attention to the **checkbox** at the bottom of the pop-up. If the checkbox is checked, your workspace will automatically be changed to the child branch. Uncheck the box if you want to stay at your current workspace.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/5.png?raw=true)

5. If you want to change your workspace to another branch, right-click on the branch you want to open and click ‘Switch workspace to this branch’. Make sure all new pending changes are checked in.

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/6.png?raw=true)

6. You may check your current workspace by looking at the directory at the bottom of the Unity Version Control window. Using the figure below as an example, my workspace now is in the child branch named ‘ElectricFieldCalculation’ which is created from the ‘main’ branch. 

![](https://github.com/Virtual-Logic-Sdn-Bhd/Electric-Field-in-VR-Unity/blob/main/image/7.png?raw=true)

> [!NOTE]
> Find out more about version control in the following links:
> 
> 1. [Unity Version Control](https://youtu.be/GEOqwtzmeP0?si=E-HtwTNLhBUrIGYs)
> 2. [How to use Plastic SCM with Unity](https://youtu.be/-oVnbRzrmhg?si=kPHPt14-9E-LfDQW)
> 3. [Branch and Merge](https://youtu.be/F5jQD9M2tno?si=_docOaDgw-5IRxu-)