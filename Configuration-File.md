[[Home]] » Configuration File

The FCOP configuration file consists of these elements:

Configuration File Elements
- fcop - The root element
  - [[Source|Configuration File Source Element]] - The Source containing files to deploy (Local filesystem only)
  - [[Target|Configuration File Target Element]] - The Target for the deploy (FTP)
  - [[Commands|Configuration File Commands Element]] - Containing the commands to execute during deploy
    - [[Copy|Configuration File Copy Element]] - To copy files from the Source to the Target
      - [[Ignore|Configuration File Copy Ignore Element]] - Ignore files matching a regular expression pattern
      - [[Rename|Configuration File Copy Rename Element]] - Rename a file before deploying

A basic template could look like below.

    <?xml version="1.0" encoding="utf-8"?>
    <fcop>
        <Source Type="File">../dist</Source>
        <Target Type="FTP">
            <Host>localhost</Host>
            <Username>ftp_username</Username>
            <Path>folder_in_root/otherfolder</Path>
        </Target>
        <Commands>
            <Copy SourcePath="app" TargetPath="." />
            <Copy SourcePath="webroot" TargetPath="public_html">
                <Ignore>^\\\.htaccess$</Ignore>
                <Rename SourcePath="\.htaccess_rewritebase" NewName=".htaccess" />
            </Copy>
            <EnsurePath TargetPath="temp" Chmod="0777" />
            <Delete TargetPath="temp" Pattern="*" />
        </Commands>
    </fcop>



