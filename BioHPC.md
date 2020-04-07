**Why use BioHPC?**
***
BioHPC is a high-performance computing environment at UT Southwestern Medical Center. It includes over 28,000 CPU cores, 60 large-memory GPU nodes, and over 10 PB of storage. Because many of the datasets generated in the Microscopy Innovation Lab are large, routinely reaching terabytes in scale, BioHPC is an invaluable resource. BioHPC provides new user training every first Wednesday of every month from 10:30 AM until 12:00 PM in the NL6.125 seminar room. Training is required to gain access. A substantial amount of information pertaining to BioHPC is available at [https://portal.biohpc.swmed.edu/](https://portal.biohpc.swmed.edu/). Currently, the following departments have access.

• Center for Alzheimer’s and Neurodegenerative Diseases

• Cecil H. and Ida Green Center for Reproductive Biology Sciences
 
• Children’s Research Institute

• Departments of Cell Biology

• Department of Biophysics

• Department of Immunology

• Department of Pathology

• Department of Radiology

• Department of Urology

• Department of Psychiatry

• Department of Internal Medicine

• Green Center for Systems Biology

• Harold C. Simmons Comprehensive Cancer Center

• Lyda Hill Department of Bioinformatics

• McDermott Center for Human Growth and Development

• Texas Institute for Brain Injury and Repair

• Peter O’Donnell Jr. Brain Institute

• Hamon Center for Therapeutic Oncology Research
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