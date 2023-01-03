# Welcome to the sar_file_analyzer wiki!
## Getting Started
### Change the admin password first   
The password is stored encrypted within a small local sqlite database. The initial password is password.  

***

![Change Password](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/change_password.png)   

***
   
### Upload your first sar file   
Hereafter you can start by uploading a sar file. The sar file must be in ascii format at the moment.
To generate it from a binaray sa file execute something like:

```
unset LANG; sar -A -t -f <sa file> > <outputfile>
```

![Upload](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/upload_sarfile.png)

***

### Start analyzing your file   
Have a first rough overview about metrics of your file.   
During the first execution the sar file will be parsed and put into a dictionary data structure. Creation
of this data structure needs some time depending on the size of the sar file. To speed up this process for 
further runs this data structure will be saved into a pickled format on disk. This already is reducing the size
to about 1/10 of the original size. Whenever the file has to be investigated further the pickled data will be
used.   


![Analyze your SAR file](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/analyze_first_sar_file_overview.png)

***

### Choose which metrics to display

![Select Metrics](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/select_headers2_display.png)

***

### Have a rough graphical overview 

![Diagrams](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/show_diagrams.png)

![](https://github.com/jschaef/sar_file_analyzer/blob/main/code/wiki_pictures/show_more_diagrams.png)