To edit the files in the filesystem for MOOS you will need to have at least 100MB or more space on your drive

## Step 1
![image](https://user-images.githubusercontent.com/80816207/179394986-4ccc912d-5de7-49bc-a0b2-f6183f170a02.png)
Go to where you downloaded MOOS and open the folder and go to the Tools folder, then go to grub2, this is our bootloader, the filesystem for MOOS is located within the bootloader, so go to boot > and double click initrd.vhd

## Step 2
![image](https://user-images.githubusercontent.com/80816207/179395070-303f49b5-cdef-45f4-9c68-4e7a0ce1aa5b.png)
You may get a security warning when you double click initrd.vhd asking if you want to open the file, click Yes so you mount the drive

## Step 3
![image](https://user-images.githubusercontent.com/80816207/179395105-8a33f2dc-db4a-40f3-8990-2e862c805ef5.png)
Then Windows Explorer will open the .vhd file, from here it's your choice to do what you want to the drive, add or remove files. Once you are finished click Eject so we can continue onto Step 4

## Step 4
![image](https://user-images.githubusercontent.com/80816207/179395247-d4051476-181f-48ce-9f31-7bc000743bd8.png)
Once ejected open your MOOS Project in **Visual Studio 2022** and click the VMware or Qemu option and it will compile the ISO as well as the initrd.vhd file you edited

## Step 5
Next you will see your files appear on the desktop. You are now finished and you can edit, mount, read, write and format the drive, thanks for reading, happy developing!

### Join our discord: https://discord.gg/WkzYFHMw
### Follow nifanfa on GitHub: https://github.com/nifanfa