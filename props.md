List or modifies properties (component.rsc)

Command options:
* _-l, --list_ - **list properties. Default: false**
* _-ll, --list-all-info_  - **list properties with all information such as range, set, etc. Default: false**
* _-a, --add_ - **add properties data (comma separated list with key=value pairs); ifproperty exists it will be updated**
* _-t, --type_ - **type when adding new properties (string, double, bool, int). Default: string**
* _-r, --remove_ - **remove properties (comma separated list)**
* _-u, --update_ - **update properties data (comma separated list with key=value pairs)**

Generic command options:
* _--exclude-components_ - **exclude component VCM files. Default: false**
* _-ro, --exclude-readonly_ - **exclude read only files. Default: false**
* _-e, --excludeRegex_ - **exlude files using regular expression (supports multiple arguments)**
* _--include-layouts_ - **include layout VCM files. Default: false**
* _-i, --inputPath_ - **component path.Default: Working directory**
* _--skip-revision-update_ - **skip revision and last modified updating (true = revision and last modified will not be updated). Default: false**
* _-R_ - ** recursive. Default: false**
