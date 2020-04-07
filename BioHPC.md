**Why use BioHPC?**
***
BioHPC is a high-performance computing environment at UT Southwestern Medical Center. It includes over 28,000 CPU cores, 60 large-memory GPU nodes, and over 10 PB of storage. Because many of the datasets generated in the Microscopy Innovation Lab are large, routinely reaching terabytes in scale, BioHPC is an invaluable resource. BioHPC provides new user training every first Wednesday of every month from 10:30 AM until 12:00 PM in the NL6.125 seminar room. Training is required to gain access. A substantial amount of information pertaining to BioHPC is available at [https://portal.biohpc.swmed.edu/](https://portal.biohpc.swmed.edu/). Currently, the following departments have access.

* Center for Alzheimer’s and Neurodegenerative Diseases
* Cecil H. and Ida Green Center for Reproductive Biology Sciences
* Children’s Research Institute
* Departments of Cell Biology
* Department of Biophysics
* Department of Immunology
* Department of Pathology
* Department of Radiology
* Department of Urology
* Department of Psychiatry
* Department of Internal Medicine
* Green Center for Systems Biology
* Harold C. Simmons Comprehensive Cancer Center
* Lyda Hill Department of Bioinformatics
* McDermott Center for Human Growth and Development
* Texas Institute for Brain Injury and Repair
* Peter O’Donnell Jr. Brain Institute
* Hamon Center for Therapeutic Oncology Research
***

**Virtual Graphical User Interfaces**
***

One of the most convenient ways to interact with BioHPC is through a virtual graphical user interface (e.g., GUI). This is the equivalent of being able to have a high-performance computer at your desktop. In reality, the desktop is a virtual desktop, located on BioHPC’s servers, and all you are doing is sending the image of the virtual desktop to your machine. The data itself is all located on BioHPC, which facilitates fast read/write times, highly parallel processing, and large amounts of RAM, regardless of your own personal computer’s specifications. To launch a virtual machine, follow these steps:

You must first be on the UT Southwestern System Intranet. If you are on campus using either WiFi or the Local Area Network (LAN), then you are fine. If you are off campus, then you will need to secure a Virtual Private Network: https://www.utsouthwestern.net/intranet/administration/information-resources/remote-access/.

• I recommend using the internet browsers Chrome or Firefox. Safari by Apple will alter filenames in subsequent steps that can interfere with launching the Web Visualization GUI.

• If this is your first time, you will need a Virtual Network Connection (VNC) program, and
[TurboVNC](https://www.turbovnc.org/) is recommended.
Go to the Web Visualization GUI Access page on BIoHPC. https://portal.biohpc.swmed.edu/terminal/webgui/

•Launch a new WebGUI job type. There are several options, and each one in the list is associated with a brief description as shown in Figure 1.1. For standard use, the 32GB node is sufficient. If you are working with larger datasets, or doing something requiring parallel processing, the 256GB node is necessary. The GPU nodes are only necessary for programs that can utilize it, like CUDA, Ilastik, or Amira. Press the button that specifies to ”Launch Job”. If there are not any available WebGUI nodes, then you will be put on a waiting list and notified when it becomes available.

***

![screenshot1](https://user-images.githubusercontent.com/52466685/78615367-ef810a80-7836-11ea-8a67-4af2a6174f64.png)

``Figure 1.1: Options provided for different interactive visualization jobs.``
***

• After launching the job, the screen should refresh. It is not uncommon for the job to state that it is ’pending a cluster slot, or provisioning. Please wait...” If it stays this way for more than a few moments, try refreshing your browser. Once successfully launched, you will be presented with a screen as shown in Figure 1.2. Select the link ”Connect with VNC client.” This will download a text file that ends in .vnc to your Downloads folder (or equilvalent). Open this file. You may need to associate it with TurboVNC if the filetype is not recognized by your computer. This should launch a virtual desktop with [TurboVNC](https://www.turbovnc.org/) that resembles the one shown in Figure 1.3. Congratulations, you are now in the matrix.

***

![screenshot2](https://user-images.githubusercontent.com/52466685/78616064-c8c3d380-7838-11ea-88d9-b0a3bcf04433.png)

``Figure 1.2: Successfully launched interactive visualization node.``
***

![screenshot3](https://user-images.githubusercontent.com/52466685/78616407-c0b86380-7839-11ea-9440-66c0ed58bddd.png)

``Figure 1.3: The RedHat linux computing desktop.``
***

**Navigating The Filesystem**
***

•Once you are on the Linux WebGUI, you will need to learn how to interact and navigate it, possibly even via the Command Line. Google is your friend. Be careful though, data is not backed up, and iyou can inadvertently delete all of your data.

•On the top of the GUI, click Places then Home. This will open a new window. Once in a new window, you can press ”Control + L” to see the file path, and to directly navigate the filesystem with the path. This will show up at the top of the browser as shown in Figure 1.4.
***

![screenshot4](https://user-images.githubusercontent.com/52466685/78616767-cebab400-783a-11ea-940f-df6296e44b22.png)

``Figure 1.4: A directory in Linux appears like a normal window, regardless of the operating system. Finding the path, and navigating via the path, can be done by pressing ”Control + L”.``
***


• Personal documents on BioHPC are stored in your /home2/yourUserName directory. This is essentially your own desktop, and the storage in this area is limited so it is best to store smaller files.

• Larger files are saved in the/project/yourDepartmentHere/yourLabHere and/archive/yourDepartmentHerdirectories. All of the Microscopy Innovation Lab data is stored in /archive/MIL/ and I will be responsible for giving you access to these data as necessary.

***

**Loading a Module**
***

BioHPC has a large array of different programs, also known as modules, that you can use to execute your research. These must be loaded each time, or you must tell Linux that you want them loaded every time you open a new WebGUI session.

To use BioHPC software modules effectively familiarize yourself with the following commands, which load, unload, list, search for, and display help about modules. Remember that you can contact biohpc-help@utsouthwestern.edu if you are unsure about a module, which version of a module to use, or if you need additional software setup. To interact with these modules, you will need to open a ”Terminal”, which should be available by pressing the ”Applications” button at the top of your screen. Once here, you can interact with the modules as follows:

• module list - This command will tell you which modules you have already loaded.

• module avail - This command tells you all of the available modules that you can interact with. If you scroll through the list, you will find that there are often multiple copies, or different versions. This is intended to permit the use of legacy software (e.g., something that only works with old code), or to isolate special features required by select individuals.

For example, under ImageJ, you will see the following:

* ImageJ/1.47
* ImageJ/fiji-20151218
* ImageJ/fiji-20151222
* ImageJ/fiji-20170425
* ImageJ/fiji-20171127-ClearVolume 
* ImageJ/fiji-20180719
* ImageJ/fiji-20191028
* ImageJ/fiji-ImageJ-MM 
* ImageJ/latest

•module load module name - Load a module, setting paths and environment in the current session. You will need to specify the exact name of the program. For example, ”module load ImageJ/fiji-20171127-ClearVolume” if you specifically want the version of ImageJ with the data rendering software ClearVolume. Once loaded, you can simply launch ImageJ by typing ”ImageJ” into the command line. Capitalization matters.

•module unload module name - Unload a module, removing it from the current session. E.g., ”module unload ImageJ/fiji-20171127-ClearVolume”

•module help module name - Help notes for a module. E.g., ”module help ImageJ/fiji- 20171127-ClearVolume”

•module –H - Help for the module command
***


**Introduction to File Permissions**
***

For security reasons, users are by default only able to modify data that they generated themselves. This minimizes the chances that you will be able to alter or destroy someone else’s data. File permissions are broken down into 3 separate attributes. Read (the ability to open), Write (the ability to save), and Execute (and the ability to execute a file as a program). If you would like to see or modify (if you have the correct permissions) what file permissions a file has, you can simply right- click on it, select properties, and then go to the permissions tab. Alternatively, in Terminal, you can see the permissions by typing ”ls -la /path/to/your/directory”. Terminal will print the permisisons three consecutive times. One for the user, one for the group, and one for everyone. Thus, rwxr–r– means that you, the user, has read/write/execute permissions. The group has read permissions, but the dash indicates that the group does not have write or execute permissions. And again, everyone (e.g., all of BioHPC) has read permissions, but not write or execute. One can also change the permissions in Terminal using the command chmod /urlhttps://en.wikipedia.org/wiki/Chmod. Importantly, you should not give everyone access to read, let alone write, where your data is stored. Data on BioHPC is not backed up and if deleted is irrecoverable. The more people who have access to your files, the more likely this is to happen.
***

**How to Get Your Data**
***


All of the data acquired by the Microscopy Innovation Lab will be made available to users in the /archive/MIL/ directory. You will only have read permissions, and you are expected to transfer your data to your own personal or lab directory in a timely fashion. Data left for more than 2 weeks will be deleted in an effort to manage space. There are several methods available for you to get your data.

* Using a WebGUI, one can simply navigate to the /archive/MIL/ directory and copy and paste the data to your own BioHPC directory.

* Using a WebGUI, one can copy the data to your own directory with the Terminal (recommended for advanced users only). cp -R /archive/MIL/yourLabName/ /project/yourDepartment/yourLab/

* If you would like to download the data to your local machine (e.g., desktop, laptop), we recommend using FileZilla https://filezilla-project.org/. Once you have the program FileZilla installed on your personal computer, you can connect to BioHPC with the following settings:
***
* Host: lamella.biohpc.swmed.edu
* Username: Your BioHPC username (not your UTSW username).
* Password: Your BioHPC password (not your UTSW password).
* Port: Leave empty, not necessary.
* Local Site: Where on your computer you would like to download the data.
* Remote Site: Where on BioHPC your data is located, e.g., /archive/MIL/yourLabName/
***

* Mounting storage on your Windows PC or Mac. You can mount your home2, project and work space on your PC or Mac to access them directly, just like a local hard disk. Please find directions at BioHPC /urlhttps://portal.biohpc.swmed.edu/content/guides/introduction- biohpc/#mountstorage.