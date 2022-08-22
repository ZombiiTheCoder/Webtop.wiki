**await must be used before any rp_ fuction**

# Archive

### you can zip a file or directory
### and choose what the zipfile's name & extension
### Archive_ZipFile(file, filename)
`await Archive_ZipFile("./Hello.exe", "TheZip.zip")`

### you can choose zipfile and directory to extract to
### Archive_UnzipFile()
`await Archive_UnzipFile("./Hello.zip", "C:/dir/")`

### you can choose zipfile and directory to extract to and goes through all the zip in one file
### Archive_UnzipFileRecursive(zipfile, dest)
`await Archive_UnzipFileRecursive("./Hello.zip", "C:/dir/")`


