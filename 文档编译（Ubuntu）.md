参考：

> * libxml2
>   - http://www.linuxfromscratch.org/blfs/view/svn/general/libxml2.html
> * libxslt
>   - http://www.linuxfromscratch.org/blfs/view/svn/general/libxslt.html
> * DocBook DTD
>   - http://www.linuxfromscratch.org/blfs/view/svn/pst/xml.html
> * DocBook XSL Stylesheets
>   - http://www.linuxfromscratch.org/blfs/view/svn/pst/docbook-xsl.html
> * HTMLTidy
>   - http://www.linuxfromscratch.org/blfs/view/svn/general/tidy-html5.html

**HTML**:

```sh
sudo apt install -y xsltproc
sudo apt install -y libxml2-utils
sudo apt install -y docbook-xml docbook-xsl
sudo apt install -y tidy

make book
make nochunks
```

**PDF**:

```sh
sudo apt install -y default-jdk
sudo apt install -y fop
sudo apt install -y libpdfbox-java
sudo apt install -y fonts-wqy-microhei fonts-wqy-zenhei

make pdf
```
