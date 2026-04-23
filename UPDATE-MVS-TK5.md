To update your **MVS TK5** installation within Macframe, follow these steps:

### **Update Instructions for MVS TK5**

#### **Step 1: Download the Update**
Download the latest update package (at the time of Update 5) from the official source:
* **URL:** [https://www.prince-webdesign.nl/tk5](https://www.prince-webdesign.nl/tk5)
* **Example URL:** [mvstk5-update5.zip](https://www.prince-webdesign.nl/images/downloads/mvstk5-update5.zip)

#### **Step 2: Extract the Files**
You need to unzip the contents of the downloaded file into your Macframe resources directory.

1.  Locate the downloaded update e.g. `mvstk5-update5.zip`.
2.  Unzip/Extract the files to the following path:
    `/Applications/Macframe.app/Contents/Resources/resources/mvs-template`
    
    *(Note: Ensure you overwrite any existing files if prompted to ensure the update is fully applied.)*

#### **Step 3: Perform IPL and Initialize Update**
Once the files are in place, you must apply the update within the MVS environment:

1.  Launch **Macframe** and perform a standard **IPL** (Initial Program Load) to boot MVS.
2.  Once the system is up and you have access to the **Macframe Console**, type the following command and press Enter:
    ```text
    /devinit 00c update.txt
    ```

#### **Step 4: Verification**
Wait for the console to process the command. This will read the `update.txt` instructions from the virtual card reader (00C) and apply the necessary changes to your MVS TK5 system.

