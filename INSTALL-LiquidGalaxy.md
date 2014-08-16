There are many LiquiGalaxy's set up configuration. In order to work with this project we've used this version https://code.google.com/r/asherat666-g-liquidgalaxy/

I've tried to improve the installation configuration in order to agilize the way that a use could install a Galaxy.

On the root folder you could find a file called install that executes the different scripts that install 

Install Ubuntu Alternate CD (I used 12.04 alternate): http://releases.ubuntu.com/

Stunnel uses SSL certificate to secure its connections, which you can easily create using the OpenSSL package:

     openssl genrsa -out key.pem 2048
     openssl req -new -x509 -key key.pem -out cert.pem -days 1095
     cat key.pem cert.pem >> /etc/stunnel/stunnel.pem

     typical usage =news
     label="drive"


Basically

Mount drive as ext4 with the following options:

     typical usage = news
     label = “drive”

     Set names
     Machine name = (lgX) lg1, lg2, lg3
     Real/Complete name = Liquid Galaxy
     Username = lg
     Group = galaxy

     Resulting name in shell > lg@lgX

Finish installation