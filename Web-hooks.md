# Introduction

Web hooks are HTTP POST calls that can be automatically executed by Netshot when some events occur.

This feature was introduced with version 0.16.

# Usage

## Supported options

As of Netshot 0.16:

* POST is only supported method.
* Possible triggers are:
  - After device snapshot
  - After JS script executed on device
  - After diagnostics performed on device
* The content of the task can be posted in either XML (`application/xml`) or JSON (`application/json`).

## How to use

Go to the _Admin_ tab, _Web Hooks_ and click _Add..._ button.

<img src="https://user-images.githubusercontent.com/14115661/105580618-bc8c1100-5d8d-11eb-810d-d8557b4dae6b.png" alt="Add Web Hook dialog" width="400"/>
