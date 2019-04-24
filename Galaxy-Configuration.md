- The galaxy server at Naturalis runs in an Ubuntu 18.04LTS instance in the OpenStack private cloud.
- Normally, the instance has an additional volume mounted for data files. **Note**: keep this in mind when taking snapshots of the instance, as the default behavior will result in a snapshot that includes the mountpoint. Perhaps unmount before taking a snapshot. In addition, generally be aware of the storage limitations of this volume.
- Additional tool wrappers are developed under the Naturalis github organization, and are named `galaxy-tool-*`, where the asterisk is the tool name. For example: [here](https://github.com/naturalis?q=galaxy-tool).
- In tool development we generally use [conda](https://conda.io) to manage the following things:
  1. dependencies, i.e. we use the `package` directives in galaxy XML to specify what needs to be installed for a 
     tool to work
  2. the location of the python interpreter, i.e. scripts are executed as `python <scriptfile.py>` rather than
     by using a shebang line in an executable script with a hardcoded location