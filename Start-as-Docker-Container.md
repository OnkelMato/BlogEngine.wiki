# Getting started

The easiest way to start a blog engine is through docker with `docker run`. The following command starts a simple read-only blog engine instance.

    docker run -p 9999:8080 thomasley/onkelmatoblogengineweb

But a simple read-only blog required either "import only" or "edit and export" settings. The following command start a blog engine  with import only settings. We need to make the `data` directory persistent and import a public certificate for validation of the export.

    docker run -v "C:\\Users\\Thomas Ley\\data-demo\\:/data" -e "ImportExport__JwtPublicCertificates__0=/data/demo.crt" -p 9999:8080 thomasley/onkelmatoblogengineweb

During the first run, this creates the database and a new empty blog. Navigating to "Admin", the import of a JWT export can be started. Details for the concept can be found in the [Token Signing Concept](Import-Export-Concept).

A sample password-free certificate pair can be found in the source code in the "certs" folder.

Creating a blog engine instance for editing and exporting requires different parameters to be defined. Be careful, some of these should never go into production/public.

    docker run -v ${pwd}/data-demo-edit/:/data -e "Blog__AllowAdministration=true" -e "ImportExport__JwtPrivateCertificates__0=/data/demo.key" -e "ImportExport__JwtPublicCertificates__0=/data/demo.crt" -p 9998:8080 thomasley/onkelmatoblogengineweb

The edit and export container requires a certificate pair, or at least one certificate pair needs to be mapped into the container. For simplicity, we make the `data` folder persistent again.
