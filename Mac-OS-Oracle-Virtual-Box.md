To set up macOS on Oracle VirtualBox, you'll need to follow these steps. Note that running macOS on VirtualBox might not always comply with Apple’s licensing agreements, so make sure you're adhering to those terms.

### 1. **Download and Install Oracle VirtualBox**
   - **Visit the VirtualBox website**: Go to the [VirtualBox downloads page](https://www.virtualbox.org/wiki/Downloads).
   - **Download the installer**: Choose the version for macOS and download the `.dmg` file.
   - **Install VirtualBox**: Open the downloaded `.dmg` file and follow the on-screen instructions to install VirtualBox.

### 2. **Obtain a macOS Installer**
   - **Download macOS**: Obtain a macOS installer from the Mac App Store or use an official macOS image (like a `.dmg` or `.iso` file) if available. The App Store will let you download installers for older versions of macOS if you have an existing Mac.

### 3. **Create a New Virtual Machine in VirtualBox**
   - **Open VirtualBox**: Launch VirtualBox from your Applications folder.
   - **Create a New VM**:
     1. Click on "New."
     2. Name your virtual machine and select "Mac OS X" as the type and the appropriate version (usually the closest version to what you're installing).
     3. Set the amount of memory (RAM) to allocate (e.g., 4 GB or more is recommended).
     4. Create a new virtual hard disk, choosing a format like VDI, and allocate a sufficient size (e.g., 40 GB or more).

### 4. **Adjust VM Settings**
   - **Select your VM**: Click on the newly created VM and go to "Settings."
   - **System Settings**: Under the "Motherboard" tab, ensure that "Enable I/O APIC" is checked.
   - **Processor Settings**: Allocate at least 2 CPUs and enable "Enable PAE/NX."
   - **Display Settings**: Increase the video memory to at least 128 MB.
   - **Storage Settings**: Click on the "Storage" tab, then select the empty optical drive and click the disk icon to choose a virtual optical disk file. Load your macOS installer `.iso` file here.

### 5. **Apply a macOS VirtualBox Configuration Script (Optional)**
   - **Download a configuration script**: For some versions of macOS, additional tweaks are needed. You can find these scripts and guides on forums and communities like [GitHub](https://github.com) or [MacRumors](https://forums.macrumors.com).
   - **Run the script**: Follow the instructions provided with the script. This often involves running terminal commands to configure VirtualBox settings.

### 6. **Install macOS**
   - **Start your VM**: Click "Start" to boot the VM.
   - **Install macOS**: Follow the on-screen instructions to install macOS as you would on a physical Mac. This might involve selecting the virtual hard drive as the installation target and going through the macOS setup process.

### 7. **Post-Installation Setup**
   - **Install VirtualBox Guest Additions**: You may need to install additional drivers or tools to improve integration and performance, although support for macOS Guest Additions can be limited.
   - **Adjust VM settings**: After installation, you may need to tweak settings like display resolution or shared folders.

### Troubleshooting
If you encounter issues, ensure you have the latest version of VirtualBox and check online forums for specific solutions related to macOS version compatibility.

By following these steps, you should be able to set up macOS on Oracle VirtualBox. Let me know if you have any specific questions or run into issues!