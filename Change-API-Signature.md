Change API Signature to:
```
 const filesData = {    
 'source_folder': {files:{}, destination},     
 'source_folder/inner_folder': {files:["img1.png", "img2.png"], destination: "c://Desktop/destination_folder/"}    
 'source_folder/inner_folder2 ': {      
    fullyChosen: true, destination: "c://Desktop/destination_folder/dest_inner_folder"      
   },     
 }  
     
copyFilesTree(filesData, source)

```

notice `destination` has been added and the recursion was removed.