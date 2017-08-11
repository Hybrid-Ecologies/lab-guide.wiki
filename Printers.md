#### Brother HL-3170CDW (BCNM Printer, 4th floor SDH)
1. Download Driver: [HL-3170CDW Drivers](http://support.brother.com/g/b/downloadtop.aspx?c=us&lang=en&prod=hl3170cdw_all)
2. Install Printer 

    MacOS: Printers & Scanners > + (add new printer)

    IP: 128.32.156.200

    Protocol: IPP

    Use: `Select Software...` or `Other...` and navigate to the driver you downloaded (HL-3170CDW series CUPS). IF you choose `Generic Postscript Printer`, the printer will give the "Access Denied" error.

3. Email Cesar (<cearto@berkeley.edu>) with your computer login to gain access. To get your computer login:

    Type in `whoami` in Terminal
4. Paper? It's in Fort Paulos on the bottom bookshelf!

Admin use:
[DNS](http://paulos2dprinter.banatao.berkeley.edu/)
#### Flexible Silver-Ink Circuit Printer - Epson ET-2550 (2D Printer, 143 SDH)
This printer exclusively uses AgIC Ink. 
Use Photo paper settings, K=100%, Quality: Quality. 
![Epson ET-2550](https://mediaserver.goepson.com/ImConvServlet/imconv/79bbe119a718ca7ca51028586d569f9fa5045d97/96Wx96H?use=productpictures)
1. Download and install the [driver](https://epson.com/Support/Printers/All-In-Ones/ET-Series/Epson-ET-2550/s/SPT_C11CE91201)
2. Load paper. Only use Circuit paper, PET film
3. For easy printing, add two new custom sizes (below) and save a Preset with Quality and Photo Glossy Paper options. 
[Sample Circuits](https://assets.agic.cc/pages/files/sample_sheet_en.pdf)
![CircuitPaper](https://github.com/Paulosophy/lab-guide/blob/master/CircuitPaper.png)
![CircuitPaper](https://github.com/Paulosophy/lab-guide/blob/master/CircuitPET.png)
![CircuitPaper](https://github.com/Paulosophy/lab-guide/blob/master/SavePreset.png)

#### Type A Machine - Series 1 (3D Printer, 143 SDH)
![TypeA](http://www.3ders.org/images2014/type-a-machines-3d-printing.jpg)

1. Add the model to `Dropbox/3DPrints-Series1` (contact Cesar for the Dropbox invite)
2. On the Paulosoraptor computer in SDH143, load the model into the local version of Cura - it is specific to the Type A machine. (Switch Display to DVI, USER - Paulosoraptor, PSWD = email cearto@) 
3. Use PLA Settings: [pla_settings.ini](https://github.com/Paulosophy/lab-guide/blob/master/series-1/pla_settings.ini)
4. Load the PLA settings via the File -> Load settings from file option. 
5. Save your .gcode file in the same `3DPrints-Series1` Folder
6. The Type A Series 1 printer is connected over ethernet (see Network Preference for troubleshooting. Or power cycle the printer). 
7. Open chrome and navigate to the Series 1 bookmark
8. Apply glue stick to the print area
9. Load the .gcode with the "Upload" button. Press the small print icon to the right of the file name to begin the print. 
10. The printer will begin the warmup sequence and then purge a small amount of filament, **catch this filament before the print begins**. 
10. You're a boss, you've successfully printed on the Series 1. See Cesar, Kevin, or Tim if you're not quite a boss. 

### Epson Perfection V550 Photo 
1. Stop taking pictures of paper with your phone, you're better than that. This scanner is great for all things high-quality: sketches in papers, photos, forms, etc. 
2. It's **located in Fort Paulos** next to Cesar's desk, USB only.
3. Download the [Epson Scan Driver](http://www.epson.com/cgi-bin/Store/support/supDetail.jsp?BV_UseBVCookie=yes&oid=231162&prodoid=63097270&infoType=Downloads&platform=All). General product info [here](http://www.epson.com/cgi-bin/Store/jsp/Product.do?sku=B11B210201)
4. Plug in the USB cord before opening Epson Scan. 
    If you get an error message `Cannot communicate with scanner` then power cycle the scanner (power button on right side) and try again. 
5. Epson scan has a bunch of settings. I prefer `.jpg` or `.pdf` images saved to downloads folder.  
