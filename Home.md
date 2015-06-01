Here is the code to retrieve the most recent file in a directory

    Private Function prvfncGetRecentFile() As String
        Dim strFileName As String = ""
        Dim strDIR As String = "c:\temp"

        Dim dir = New System.IO.DirectoryInfo(strDIR)
        Dim file = dir.EnumerateFiles("GLNo1_*.csv").OrderByDescending(Function(f) f.LastWriteTime).FirstOrDefault()

        If file IsNot Nothing Then
            Dim path = file.FullName
            strFileName = path

        End If
        Return strFileName

    End Function

In this example we only look at files that are of csv type and begin with "GLNo1_" ... you can make the file name anything you want.