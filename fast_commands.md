**fast commands**
## reverse engineering:  
GUI: ghidra  
ROPgadget --binary ./arm_bin --thumb        # ARM Thumb-режим  
ROPgadget --binary ./file --only "pop|ret"  # x86  
ROPgadget --binary ./file --only "pop"      # ARM: искать pop {...pc}  
strings -n 6 <filename> | grep "flag"  
strings -n 6 <filename> | less  
strings -n k <filename>, where k - number of output strokes  
file <filename> | flags: -i  
readelf <filename> | flags: -h , -a  
nm <filename>  
gdb ./filename | flags: -q (after --> disas main)  
checksec --file=<filename>  

radare2 <filename> | flags: -A   
r2 -d <filename> (inside r2: aaa -> afl -> pdf @main)  
binwalk <filename>  
upx -d binary (unpack)  
objdump -s -j .rodata <filename>  
xxd <filename> | head  
hexdump <filename> | flags: -C  

**pwn:**  

checksec ./filename  
file ./filename  
objdump -d ./filename  
gdb ./filename  
python3 -c "from pwn import *; print(cyclic(200))"  
cyclic_find(ADDR)  
ltrace ./filename  
strace ./filename  
ROPgadget --binary ./filename  
ROPgadget --binary ./filename --only "pop|ret"  
one_gadget libc.so.6  
readelf -d ./filename  
ldd ./filename  
nc ip pirt  
patchelf --set-interpreter ./ld-linux.so  
patchelf --replace-needed oldlibc.so newlibc.so ./filename  
libc-database (searcch libs version by symbols)  

**web:**  

GUI: burp, jwt_tool (but I can use burp for jwt as well)  

sqlmap -u "url" --dbs  
sqlmap -u "url" --dump  
gobuster dir -u http://target -w wordlist.txt  
dirb http://target  
ffuf -u http://target/FUZZ -w wordlist.txt  
nikto -h http://target  
whatweb http://target  
curl -I http://target  
curl -s http://target/robots.txt  
wfuzz -c -z file,wordlist.txt --hc 404 http://target/FUZZ  
xsstrike -u "url"  
hydra -l admin -P rockyoutxt <target> http-post-form  
nmap -sV -p- target  

**osint:**    
GUI: haveibeenpwned, censys , crt.sh - search certificates by domain , shodan(huynya), github dorking  

whois target.com  
dig target.com ANY  
dig target.com MX  
nslookup target.com  
host target.com  
theHarvester -d target.com -b all  
sherlock <username>  
maigret <username>  
exiftool image.jpg  
exiftool -gps* image.jpg  
subfinder -d target.com  

**forensics** (commands for wireshark in general): 
GUI: wireshark  

filters in wireshark:  
http , ftp, dns, tcp.port==80 , ip.addr==x.x.x.x, http.request=="POST"  

binwalk filename.pcap  
foremost -i capture.pcap -o output/  

**steghide\stego**  

zsteg -a filename.png  
zsteg filename.png  
zsteg -a filename.png > out.txt  
(zsteg doesnt work with .jpeg, only .png, .bmp, .gif)  

steghide info filename.jpg  
steghide extract -sf filename.jpg -extract (if password is required and is not " ", use steghide then or input it)  
steghide extract -sf filename.jpg -p "<password>" -- extract with password  
steghide extract -sf filename.jpg -xf out.bin -- extract in certain file  

stegseek filename.jpg rockyou.txt  
stegseek filename.jpg /usr/share/wordilsts/rockyou.txt -- full path in kali  
stegseek --crack -sf  filename.jpg -wl rockyou.txt  
stegseek filename.jpg rockyou.txt -xf out.txt -- save result in out.txt  
(steghide and stegseek dont work with .png)  

unzip filename.zip  
unzip -l filename.zip -- view what inside without unpacking  
unzip -P password filename.zip -- if you know the password  

7z x filename.7z  
7z l filename.zip --list content  

password brute-force on zip:  
zip2john filename.zip > hash.txt  
john hash.txt  
john --show hash.txt  
john --wordlist=rockyou.txt hash.txt  


hashcat -m 13600 hash.txt rockyou.txt -- zip (WinZip)  

rar:  
rar2john filename.rar > hash.txt  
john hash.txt  
unrar x filename.rar  

7z:  
7z2john.pl filename.7z > hash.txt  
john hash.txt  

built-in archive inside other file:  
binwalk -e filename --usually find hidden zip/rar inside image  
foremost -t zip -i filename -o output/  



---  


**SPECIAL CASES (individuals cases which I met in my ctfs and found pretty useful):**  

---

example: we have a picture with text "nothing". text is white and backgound is black, nothing else. Main idea - there is additional text for flag, but this text is different from background color by several pictures - u cannot notice it by eye by biology.So there I understood exactly which color was in the background , and then fiill out pixels that are the same that my original backround color. As a result, pixels that hide my flag will be different and maybe I can see it. Commands:  

convert <filename> -format "%[pixel:p{5,5}]\n" info:  -- it giving us the color of certain pixel on 5,5 coordinates in format srgb(), for example srgb(24,26,33)  

**convert nothing.png -fill black -opaque "srgb(24,26,33)" -level 0.1% out.png** (out.png - new formated picture) -- it finding all pixels that match with srgb(24,26,33) and fill it in black color (0,0,0). -level 0.1% here is diapason 0-1% out 255 (0-2.5), 0 become black and everything else became white  

other usefull commads for this case:  
convert filename.png -format %c histogram:info- | sort -rn -- list of all unique colors with amount of pixels  
convert filename.png -separate ch_%d.png -- sort file on R/G/B channels by separate files  
convert filename.jpg -equalize out.png -- balance histogram  

its actually works with .jpg as well, but not on 100% due to lossy-compressing, these commands show their best with .png  

---















 







































