# Automatic renaming script for windows PCs


## The first method :

**The script :**

```
#Define the Operating system name
$OS = "win"

#Search for the IP address of the device
$IP = (Invoke-WebRequest -uri "http://ifconfig.me/ip" -UseBasicParsing).Content

#With the IP address, construct the URL to make an api call, to find out from what country this IP address comes from
$URL = "https://ipapi.co/"+ $IP +"/country/"
$Country = (Invoke-RestMethod -Method 'GET' -Uri $URL -UseBasicParsing).ToLower()

#Get the serial number of the device
$SerialNumber = (Get-WmiObject -Class Win32_BIOS).SerialNumber

#Build the Device Name thanks to all of the above
$DeviceName = $Country + "-" + $OS + "-" + $SerialNumber

#Finally, rename the Device
Rename-Computer -NewName $DeviceName -Force
```
### PS : you could add a line where you give a good exit code if the name is already the same (valid for both methods)

## How to add this script to intune (as of 07/03/2024):


 ## Follow those steps to create a script :

![Capture d’écran 2024-03-07 à 16.12.59.png](lnkykQnEITVs)

![Capture d’écran 2024-03-07 à 16.13.21.png](0M9IJxVKP6Wl)


## Insert the script to the first box, then select no for the following boxes (the first one allows you to be admin)

![Capture d’écran 2024-03-07 à 16.13.44.png](R4OCjjykxSVw)


## After clicking on next, add a group to which the script will be assigned, finally you can click on next and add

![Capture d’écran 2024-03-07 à 16.13.58.png](O9RQNC7Ocbo1)

## Now you can go and see the status of your script
![Capture d’écran 2024-03-07 à 16.14.39.png](0AkKVmSFZKee)

![Capture d’écran 2024-03-07 à 16.14.56.png](f02LVziT9v5S)




# Same script as above but with Username instead of the Serial Number

## I tried to create a similar script, but with the first letter of the name and his family name instead of the Serial Number. It had issues, but it seemed like I was finishing resolving all the issues I had with the script. Unfortunately I did not have enough time.


### While I was trying, I find out that I would need two scripts to have all the information.
### The first one runs using the logged on user credentials, to get the UserPrincipalName, and write it to a file.
### The second one runs with admin privileges, to change the name of the device, with the information of the above created file.

### Here are the scripts :

**Write the User Principal name to a file :**

```
#Location of the file With the User Principal Name
$UPNFile = "C:\Users\Public\Documents\UserPrincipalName.txt"

#Check to see if the file exists
if(!(Test-Path -path $UPNFile -PathType Leaf)){
    #Create the file
    New-Item -Path $UPNFile -ItemType File
   
    #Hide the file from the user
    attrib +h $UPNFile
   
    #Obtain the User Principle Name and write it to the file
    $UPN = whoami /upn
    $UPN | Set-Content $UPNFile
    Write-Host "File Created"
}else{
    #If the file exists, overwrite the User Principle Name
    Write-Host "File already created, writing User Principal Name"
    $UPN = whoami /upn
    $UPN | Set-Content $UPNFile
}
```

**Get all the information and change the hostname**

```
#Location of the file With the User Principal Name
$UPNFile = "C:\Users\Public\Documents\UserPrincipalName.txt"

#Check to see if the file exists, if not throw an error and exit the script
if(!(Test-Path -path $UPNFile -PathType Leaf)){
    Throw "UserPrincipalName.txt does not exist "
}

#Firstly, find out which Operating System is running, secondly find the public IP of host, and finally get the User Principal Name of the user
$OS = "win"
$IP = (Invoke-WebRequest -uri "http://ifconfig.me/ip").Content
$email = Get-Content $UPNFile

#Find out with the IP where the Host is located
$URL = "https://ipapi.co/"+ $IP +"/country/"
$Country = (Invoke-RestMethod -Method 'GET' -Uri $URL).ToLower()

#Split the User Principal Name into a First name and second name
$Fullname=$email.Split('@')[0]
$Fullname2=$Fullname.split('.')
$FirstName=$Fullname2[0]
$Surname=$Fullname2[1]

#Create the username from the Name and Surname
$UserName = $FirstName.Substring(0,1) + $Surname.Substring(0,7)

#Create the hostname
$DeviceName = $Country + "-" + $OS + "-" + $UserName

#Set the Hostname
Rename-Computer -NewName $DeviceName -Force
```

## Below you have the raw script that I used for testing, the one thing changing,  is that there is a log file created with some information.


```
Function Log-Message()
{
 param
    (
    [Parameter(Mandatory=$true)] [string] $Message,
    [Parameter(Mandatory=$true)] [string] $LogFilePath
    )
    Try {
        #Add Content to the Log File
        Add-content -Path  $LogFilePath -Value $Message
        Write-host "Message: '$Message' Has been Logged to File: $LogFilePath" -f Yellow
    }
    Catch {
        Write-host -f Red "Error:" $_.Exception.Message
    }
}

$UPNFile = "C:\Users\Public\Documents\UserPrincipalName.txt"

if(!(Test-Path -path $UPNFile -PathType Leaf)){
    Throw "UserPrincipalName.txt does not exist "
}

$LogFile = 'C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\NamingScript.log'
$Date = $(Get-date -format "dd-MM-yyy_hh-mm-ss_tt")

#Firstly, find out which Operating System is running, secondly find the public IP of host, and finally get the email of the user
$OS = "win"
$IP = (Invoke-WebRequest -uri "http://ifconfig.me/ip").Content
$email = Get-Content $UPNFile

#Find out with the IP where the Host is located
$URL = "https://ipapi.co/"+ $IP +"/country/"
$Country = (Invoke-RestMethod -Method 'GET' -Uri $URL).ToLower()

#Split the e-mail into a First name and second name
$Fullname=$email.Split('@')[0]
$Fullname2=$Fullname.split('.')
$FirstName=$Fullname2[0]
$Surname=$Fullname2[1]

#Create the username from the Name and Surname
$UserName = $FirstName.Substring(0,1) + $Surname.Substring(0,7)

#Create the hostname
$DeviceName = $Country + "-" + $OS + "-" + $UserName

#Set the Hostname
Rename-Computer -NewName $DeviceName -Force

#All log messages written to the log file
Log-Message "`n`n-------------- $Date --------------" -LogFile $LogFile
Log-Message "The Operating System is : $OS" -LogFile $LogFile
Log-Message "The Hosts public IP is : $IP" -LogFile $LogFile
Log-Message "The logged in user is : $email " -LogFile $LogFile
Log-Message "The Coutry retrieved from the hosts IP is : $Country " -LogFile $LogFile
Log-Message "The users first name : $FirstName " -LogFile $LogFile
Log-Message "The users surname : $Surname " -LogFile $LogFile
Log-Message "The final device name : $DeviceName " -LogFile $LogFile
```