# LibreOffice
If you want microsoft office/365 but want a free open source alternative I recommend getting LibreOffice!

- Runs on Raspberry pi
- Free & Open Source
- Very similar to Microsoft 365
- Fully offline
- Reads and writes .docx, .xlsx, .pptx

Apps included
- Writer (Word)
- Calc (Excel)
- Impress (PowerPoint)

### Why is LibreOffice better than other alternatives like Nextcloud or OnlyOffice?
- Nextcloud's office apps are fully browser based
- LibreOffice is a native linux application, it is fast and stable
- It has more features than OnlyOffice

### Will installing slow down your raspberry pi?
- No, it will NOT slow down your Raspberry pi in any meaningful way
- It only uses CPU and RAM when you open it (it's not running in the background)
- It takes up around 1 GB of disk space, which is fine (especially on an SSD)

# Install on Raspberry Pi
Some versions of Raspberry Pi OS already come with it. If not:
```
sudo apt update
sudo apt install libreoffice -y
```
(You can also install it from **Menu → Preferences → Recommended Software → Office**.)

Then it should pop up in your raspberry pi main menu under **Office**

<img src="./img/pi-libreoffice-1.jpg" alt="pi screen" width="200"/>  

https://www.youtube.com/watch?v=x44bda1dz84  
^ This video gives more tips to make it more like microsoft

For example:
Switch to tabbed view (**View → User Interface → Tabbed**)  

<img src="./img/pi-libreoffice-2.png" alt="pi screen" width="400"/>  

<img src="./img/pi-libreoffice-3.png" alt="pi screen" width="400"/>  
