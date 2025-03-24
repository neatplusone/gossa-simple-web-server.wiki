Welcome to the gossa-simple-web-server wiki!

CLI Automation POST Usage example:  
Will new folder(s) be made if it does not exist? - To be tested.

when gossa server cli
`./gossa-linux-x64 -h 0.0.0.0 -p 8025 -prefix /rw/ myfolder-rw-only`
 
```
$OutputFile = "test.txt"
$UploadAPI_Endpoint = "http://localhost:8025"
$UploadAPI_Directory = "rw"
 
curl.exe -v -X POST -H "gossa-path: /$UploadAPI_Directory/$OutputFile" -F "$OutputFile=@$OutputFile" $UploadAPI_Endpoint/$UploadAPI_Directory/post
 
function Send-GossaFile {
    [CmdletBinding()]
    param(
        # Local file path to upload
        [Parameter(Mandatory=$true)]
        [string]$FilePath,
 
        # Full base URL up to the /rw path (adjust as needed)
        [Parameter(Mandatory=$true)]
        [string]$BaseUrl = "$UploadAPI_Endpoint/$UploadAPI_Directory"
    )
 
    # Extract just the file name from the path
    $FileName = [System.IO.Path]::GetFileName($FilePath)
 
    # "gossa-path" must point to the folder or subpath on the server
    # Because the original cURL sets "gossa-path: /$UploadAPI_Directory/$OutputFile"
    # we do the same here:
    $headers = @{
        "gossa-path" = "/$UploadAPI_Directory/$FileName"
    }
 
    # For the form fields, the key (the "name" in form-data) must match
    # $FileName, just like you had "test-122529.txt=@test-122529.txt" in cURL
    $formData = @{
        $FileName = Get-Item -Path $FilePath
    }
 
    # The final POST endpoint is basically $BaseUrl + "/post"
    $postUrl = Join-Path -Path $BaseUrl -ChildPath "post"
 
    Write-Verbose "Posting to $postUrl with file name = $FileName"
 
    # Send multipart/form-data
    Invoke-WebRequest `
        -Uri $postUrl `
        -Method Post `
        -Headers $headers `
        -Form $formData `
        -Verbose
}
 
Send-GossaFile -FilePath $OutputFile -BaseUrl "$UploadAPI_Endpoint/$UploadAPI_Directory"
```