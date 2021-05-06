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

`
Imports System
Imports System.Net

Module Program
    Sub Main(args As String())
        Console.WriteLine("Hej Världen !")
        Using client As New WebClient
            ' Set one of the headers.
            client.Headers("User-Agent") = "Mozilla/4.0"
            client.Credentials = New NetworkCredential("******", "*******")


            Try
                client.DownloadFile("http://<ip-adress>/jasperserver/rest_v2/reports/RCReports/<report-name>.pdf",
                                "C:\Users\xxxxx\yyyyy\<choose-a-filename>.pdf")
            Catch ex As Exception
                Console.WriteLine("Error !" + ex.Message)
            End Try
            Console.WriteLine("Success")

        End Using

    End Sub
End Module
`
