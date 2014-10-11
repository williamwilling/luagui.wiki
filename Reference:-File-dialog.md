#File dialog

A dialog that allows the user to select a file.

##Members

property | description
---------|------------
`filters` | A set of file filters that determine which files are visible in the file dialog.
`file_name` | The full path of the file the user selected in the file dialog.
`file_names` | A list of the files the user selected in the file dialog.
`multiselect` | `true` if the user can select multiple files in the file dialog, `false` if the user can select just one.

function | description
---------|------------
`open()` | Shows the file dialog and allows the user to select a file the application will open.
`save()` | Shows the file dialog and allows the user to select a file the application will save data to.