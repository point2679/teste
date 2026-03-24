# Proprix Installation Guide on Synology DS118

This document provides detailed instructions for deploying Proprix on a Synology DS118, utilizing Web Station, Nginx, PHP 8.2, and MariaDB.

## Prerequisites
- Synology DS118 with DSM installed.
- Web Station package installed through the Package Center.
- PHP 8.2 package installed through the Package Center.
- MariaDB package installed through the Package Center.

## Step 1: Configure Web Station
1. Open **Web Station** from the Synology main menu.
2. Click on **Create** to set up a new virtual host.
3. Choose the **HTTP** or **HTTPS** option based on your preference.
4. Under **Document Root**, select or create a folder where Proprix will reside (e.g., `/volume1/web/proprix`).
5. Make sure your PHP version is set to **PHP 8.2**.
6. Click **Next**, review the settings, and click **Apply**.

## Step 2: Setting Up Nginx
1. Navigate to **Control Panel** > **Web Services**.
2. Ensure that **Nginx** is selected as the web server.
3. Go to the **Web Application** tab and configure Nginx settings appropriately to support PHP.

## Step 3: Configuring PHP 8.2
1. In the **Package Center**, ensure that PHP 8.2 is enabled.
2. Go to **PHP Settings** within Web Station.
3. Find and configure the necessary extensions required by Proprix (e.g., `pdo`, `mbstring`).

## Step 4: Setting Up MariaDB
1. Open **MariaDB** from the main menu.
2. Create a new database for Proprix:
   - Use a name like `proprixdb`.
   - Set the appropriate permissions for your user.
3. Note down the database name, username, and password for later use within Proprix.

## Step 5: Deploying Proprix
1. Download the Proprix files from the official repository.
2. Upload the downloaded files to the previously set document root folder (e.g., `/volume1/web/proprix`).
3. Navigate to `192.168.31.100/proprix/` in your browser to initiate the installation process.
4. Follow the on-screen instructions to complete the installation, providing the database details created in the previous steps.

## Conclusion
You should now have Proprix installed and configured on your Synology DS118. For further assistance, please refer to the official Proprix documentation or community forums.