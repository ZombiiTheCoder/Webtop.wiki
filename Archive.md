Welcome to the Webtop wiki!

# API

**await must be used before any rp_ fuction**

# Archive

### you can zip a file or directory
### and choose what the zipfile's name & extension
### rp_zip(file, filename)
`await rp_zip("./Hello.exe", "TheZip.zip")`

### you can choose zipfile and directory to extract to
### rp_unzipFile()
`await rp_unzipFile("./Hello.zip", "C:/dir/")`

### you can choose zipfile and directory to extract to and goes through all the zip in one file
### rp_unzipSource(zipfile, dest)
`await rp_unzipSource("./Hello.zip", "C:/dir/")`


