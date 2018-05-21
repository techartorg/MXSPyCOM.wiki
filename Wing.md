def max_execute_script( ):
   app = wingapi.gApplication
   doc = app.GetActiveDocument( )
   if doc:
      # Save the active doc first
      wingapi.gApplication.ExecuteCommand( 'save' )

      filepath = doc.GetFilename( ) # This method is misnamed, as it returns the filepath.
      mxspycom_filepath = r"C:\\Program Files\\MXSPyCOM\MXSPyCOM.exe"

      if os.path.exists( mxspycom_filepath ) and os.path.exists( filepath ):
         subprocess.Popen( [ mxspycom_filepath, "-s", filepath ] )