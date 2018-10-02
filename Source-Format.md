Salesforce projects that use the new CLI and VS Code use what we call "source format" for the metadata. This format differs from the previous "metadata format" in several ways. You can read about the details of this new format on the [docs site](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_source_file_format.htm).

## Version Control

One key advantage for the new source format is that it simplifies how your Salesforce metadata is stored and managed in version control systems.

For example, in the past a custom object would be one large XML file. If you made a change to a custom field you would see that change represented as a commit to the single large file. Now, with the expanded format, the commit history will show for just that single field making it much easier to determin what has changed and when.

Secondly, the expanded source format helps avoid merge conflicts. If two developers are working on the same custom object, in the past it would have been likely that a conflict would have happened (say if they both added a custom fields). Now, because changes are more likely to be in their own files, the conflicts will be greatly reduced.
