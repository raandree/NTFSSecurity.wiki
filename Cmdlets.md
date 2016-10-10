### Get-NTFSAccess
Returns a list of all access control entries found on the given object(s).

    #Get permissions from all files or folders in the current folder
    dir | Get-NTFSAccess
    
    #to read the permissions of a specific file
    Get-NTFSAccess -Path C:\Windows

asad