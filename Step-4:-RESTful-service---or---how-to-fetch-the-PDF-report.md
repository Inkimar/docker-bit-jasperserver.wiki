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

****************************
 Imports System
Imports System.Net

Module Program
    Sub Main(args As String())
        Console.WriteLine("Hej Världen !")
        Using client As New WebClient
            ' Set one of the headers.
            client.Headers("User-Agent") = "Mozilla/4.0"
            client.Credentials = New NetworkCredential("user", "bitnami")


            Try
                client.DownloadFile("http://193.10.57.100/jasperserver/rest_v2/reports/RCReports/FyndIN210409.pdf",
                                "C:\Users\ingierli\Postman\jasper-2.pdf")
            Catch ex As Exception
                Console.WriteLine("Error !" + ex.Message)
            End Try
            Console.WriteLine("Success")

        End Using

    End Sub
End Module

