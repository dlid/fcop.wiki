[[Home]] » [[Configuration File]] » Source Element

The Source Element must have a Type attribute with the value "File". The text content of the element must be a relative or absolute path to the root directory where your files are located.

This directory will be the root path for all Source references in all [[Commands|Configuration File Commands Element]].

The relative path will be from the Configuration File path. If you have the following folder structure:

    /MyApplication
      dist/
        public_html/
        framework/
      deploy/
        FCOP-TEST.xml

"FCOP-TEST.xml" is the configuration file, and you want to deploy the content of the "dist" folder then you should define the Source element like this.

    <Source Type="File">../dist</Source>

And then you need to specify which folders below the dist folder you want to copy. This is done in the [[Commands|Configuration File Commands Element]] element

    <Copy SourcePath="public_html" />

In this case we only deploy the "public_html" folder. The "framework" folder will be ignored.