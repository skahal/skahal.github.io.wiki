# FAQ

How can I update the press-kit?
Our press-kit, that can be accessed by the "Press" menu of the site, is created using do dopresskit() version from [presskit.html](https://github.com/pixelnest/presskit.html).

The source data.xml and images are in the /press/src folder and the generate result is in the /press/kit folder.

To update the kit folder you need to run the following shell:

```shell
/press/kit/buildKit.sh
```