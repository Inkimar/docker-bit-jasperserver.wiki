# Intro
remember, the jasperreports server is only available within the firewalls.

# cURL

## Linux

1. `curl --verbose -u <user>:<psw>  http://<ip>/jasperserver/rest_v2/reports/RCReports/FyndIN210409.pdf --output 20210505-fyndin.pdf`

## Windows
Cygwin64-terminal, 'curl' är inbyggt

1. `curl --verbose -u <user>:<psw>  http://<ip>/jasperserver/rest_v2/reports/RCReports/FyndIN210409.pdf --output 20210505-fyndin.pdf`
2. `cp 20210505-fyndin.pdf  C:/Users/<user>`
3. open the 20210505-fyndin.pdf 
4. confirm if it is the correct report with the proper content


# postman

# VB.NET