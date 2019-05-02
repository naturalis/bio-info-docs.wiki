- The current installation is documented [here](https://github.com/naturalis/Galaxy-installation)
- The galaxy server at Naturalis runs in Ubuntu 18.04LTS instances in the OpenStack private cloud. The intended
  pattern is that there is at least a test/development instance (with relatively limited resources) and a 
  production instance (with more resources), which is a snapshot of the most recent stable state of the dev
  instance. Other snapshots of the dev instance may be launched incidentally, e.g. to allow for tool development
  by students.
- Normally, the instances have an additional volume mounted for data files. **Note**: keep this in mind when taking snapshots of an instance, as the default behavior will result in a snapshot that includes the mountpoint. Perhaps unmount before taking a snapshot.
- Additional tool wrappers are developed under the Naturalis github organization, and are named `galaxy-tool-*`, where the asterisk is the tool name. For example: [here](https://github.com/naturalis?q=galaxy-tool).
- In tool development we generally use [conda](https://conda.io) to manage the following things:
  1. dependencies, i.e. we use the `package` directives in galaxy XML to specify what needs to be installed for a 
     tool to work
  2. the location of the python interpreter, i.e. scripts are executed as `python <scriptfile.py>` rather than
     by using a shebang line in an executable script with a hardcoded location