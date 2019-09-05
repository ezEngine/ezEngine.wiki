The following tools are available in ezEngine.

## ArchiveTool

This tool is used to create .ezArchive files from folders. Archives can be mounted as data directories and the contained data will be compressed.

The ArchiveTool can also be used to extract existing archives.

For up-to-date information how to use the ArchiveTool, please look at `ArchiveTool.cpp`.

## Editor

See [ezEditor](ezEditor).

## FileServe

This is the GUI front-end and the server of the file-serving functionality. It is used to stream project data over a network to a connected (mobile) device.

## Inspector

See [ezInspector](ezInspector).

## MiniDumpTool

This tool writes a mini-dump (memory, call-stacks) of an application. This is used for diagnosing why an application crashed. It is mostly used by the ezTestFramework.

## Player

The ezPlayer is a stand-alone application that can run any ezEngine game that is properly embedded in its own DLL. The ezEditor can launch a scene directly in the ezPlayer application.

## ShaderCompiler

A command-line application to (pre-) compile shader permutations.

## TexConv

A command-line application that is used to convert textures to optimized formats. Run `TexConv.exe -help` to get a description how to use it.


## See Also

* [ezInspector](ezInspector)