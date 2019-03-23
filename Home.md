Welcome to the ArcGIS Online tool

    agtool login
    agtool updateItem -i /tmp/hello.txt -o Documents/hello.txt
    agtool updateItem Documents/hello.txt -description "{description}"
    agtool updateItem Documents/hello.txt -snippet "{snippet}"
    agtool updateItem Documents/hello.txt -licenseInfo "{licenseInfo}"
    agtool updateItem Documents/hello.txt -accessInformation "{accessInformation}"
    agtool updateItem Documents/hello.txt -thumbnail ~/Documents/thumbnail.jpg
    agtool cat Documents/hello.txt

