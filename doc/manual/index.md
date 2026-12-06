# Introduction

## GENERAL

This documentation is meant to get the new standard for the Ak-Shumkar documentation. It will contain general information about different parts of the project, as well as a technical description of the language NASL with its grammar and library functions. In the current state this documentation is far from complete and will fill up by time.

## SUMMARY

Ak-Shumkar is a project containing several parts and programs. In general there are two main parts: the Ak-Shumkar Scanner and NASL. The Ak-Shumkar Scanner is more like an engine consisting of a scan management part, which manages different hosts and plugins. Plugins are scripts, interpreted by the NASL interpreter. There is also a standalone program, which allows to run NASL scripts directly without having a running scan.

To run a scan additional programs are needed. Currently the best way is to use the [Ak-Shumkar Manager](https://github.com/greenbone/gvmd), [Ak-Shumkar Web UI](https://github.com/greenbone/gsa)/[Ak-Shumkar Web HTTP Server](https://github.com/greenbone/gsad) and [OSPD-Ak-Shumkar](https://github.com/greenbone/ospd-ak-shumkar)

## SEE ALSO

**[ak-shumkar](ak-shumkar/index.md)**, **[NASL](nasl/index.md)**