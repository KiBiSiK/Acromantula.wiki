# API Documentation

Acromantula exposes an RPC server on port 26666 which allows interaction between a front-end application and the acromantula server. This document provides a quick overview and documentation about the different exposed rpc services and endpoints. This is a rough overview which endpoints exist and what they do. Exact message specifications and argument types should be retrieved from the respective proto file.

## Workspace
The first rpc service (`workspace.proto`) provides access to the workspace and its files. It supports basic CRUD functionality for files and file transfer. It does not provide access to converted files (conversions like disassembly, decompilation, image conversions, etc). Those can be found in the `view.proto` service.

The most important message when interacting with files looks like this:
```proto
oneof fileId {
  int32 id = 1;
  string filePath = 2;
}
```
It expects either an id (derived from the `FileEntity` message that is returned by `listFiles`) or a (partial) path to the file in the file-tree. This path must be a unique suffix to the full path. For example, if the workspace file tree looks like this:
```
root/
├─ folder_a/
│  ├─ file_1
├─ folder_b/
│  ├─ file_1
```
Then `file_1` is not a unique suffix, but `folder_a/file_1` is, as is `root/folder_a/file_1`.

#### Endpoints
* `listFiles` a function to list the entire or part of the workspace file tree. It takes a `fileId` (see above) as an argument. If `filePath` is a blank string "", the workspace root is assumed as the path. It will return the file tree underneath the path given as argument.
* `showFile` a function to transfer file contents to the front-end. It takes a `fileId` (see above) and an integer `chunkSize`. It will then stream the contents of the given file in chunks of the given size. The stream also contains the full file size, so the front-end can calculate the progress, and a status flag.
* `createFile` creates an empty file in the workspace. Takes a `fileId` as the parent and a file name.
* `replaceFile` replaces a file's content with new bytes. The content is not streamed but transferred in full.
* `deleteFile` deletes a file (and all children if the file is a directory)

Most endpoints may throw errors, if the file structure does not support certain operations. For example, if the user attempts to create a file in an archive structure that does not support adding new files, the endpoint will return an appropriate error message which has to be relayed to the user.

## View
The `view.proto` service provides procedures to view files in converted formats. Supported formats are finite and plugins cannot add new formats, as the front-end must be aware of all formats for proper display.
Supported formats include:

* PNG image files
* Rich Text Files with [Monaco](https://github.com/microsoft/monaco-editor/)-style enrichment
* Further formats to be specified in the future

The service provides a list of conversions available to the front-end. The front-end can then chose to view a file using one of the conversions from the list. A conversion may chose not to convert a file, if it is in an unknown format, in which case an appropriate error will be returned.
Conversions may also state a preferred file extension for convenient export of the converted file.

#### Endpoints
* `getViewTypes` returns a list of supported conversions
* `view` converts a requested file and streams it to the caller
* `exportView` converts a requested file and exports it the a specified location

## Importing
The `import.proto` service provides procedures for importing files into the workspace. Since the importers chose which files they want to handle, there is only one endpoint exposed which just accepts files and nothing else.

#### Endpoints
* `importFile` takes a URL which the importer will download a file from and import into workspace.

## Exporting
The `export.proto` service provides procedures for exporting files from the workspace. It offers a list of available exporters and preferred file extensions associated with each exporter. By default, acromantula can export a file unchanged or zip-compressed. Plugins can add their own exporters.

#### Endpoints
* `getExporters` returns a list of available exporter strategies and their preferred file extension (if any), as well as a list of archive types that are supported by an exporter. If the list is empty, the exporter can export any file or directory.
* `exportFile` exports a file or file tree with the given exporter to a target path.