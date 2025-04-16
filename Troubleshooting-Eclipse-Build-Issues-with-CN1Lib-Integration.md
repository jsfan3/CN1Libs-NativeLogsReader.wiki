This page documents the steps to resolve common build and IDE warnings encountered when integrating CN1Lib into an Eclipse project on Linux. It covers both the Maven configuration and the Eclipse Build Path adjustments necessary to eliminate compilation errors and warnings.

## Overview

When working with CN1Lib in Eclipse, you might run into the following issues:

- **Compilation Errors:** Despite the project compiling correctly from the command line, Eclipse might report errors such as `The import net cannot be resolved` during compilation.
- **IDE Warnings:** Even after successful compilation, warnings may persist in the IDE, causing concern even though they do not affect the final build.

The steps below describe how these issues were diagnosed and resolved.

## Step 1: Resolve Compilation Errors via Maven Update

Since the project is built using Maven, it is essential to ensure that Eclipse has the latest dependency and configuration information from your `pom.xml`.

1. **Right-Click on the Project:**  
   In the Package Explorer, right-click on your project (or the specific module facing issues).

2. **Select Maven → Update Project:**  
   - Choose **Maven → Update Project...** from the context menu.
   - In the update dialog, ensure that the options to update snapshots and releases are checked. This forces Eclipse to download and refresh the necessary dependencies.

3. **Apply and Confirm:**  
   After updating, Eclipse should be able to locate the dependencies correctly, and the primary compilation errors should be resolved.

![Github 2025-04-16 -  Update Maven project](https://github.com/user-attachments/assets/4ced4d18-1e6e-4d7d-ae2f-f3ffdb030b19)


## Step 2: Resolve IDE Warning "The import net cannot be resolved"

Even after updating Maven, you may notice a warning in the IDE regarding the package import for `net`. This occurs because the Eclipse incremental compiler cannot find the file in its configured Build Path.

### Adjusting the Build Path

1. **Open Project Properties:**  
   - Right-click on the problematic project module (e.g., `testinglib-common`) in the Package Explorer.
   - Select **Properties**.

2. **Navigate to Java Build Path:**  
   - In the properties window, click on **Java Build Path**.
   - Review the **Source** and **Libraries** tabs.

3. **Add the Missing Library:**  
   - Go to the **Libraries** tab.
   - Click **Add JARs…**.
   - Locate and add the `main.zip` file found in the `/NativeLogsReader/jars` folder.

   This step ensures that the library containing the `net` package is visible to the Eclipse incremental compiler.

![Github 2025-04-16 - Java Build Path](https://github.com/user-attachments/assets/2ccdefb3-8a2d-4df2-bc7f-3f9270f82055)


