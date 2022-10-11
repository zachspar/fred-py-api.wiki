## Intro
Welcome to the FRED Command-line Interface and Python `fred-py-api` wiki!

*Please Note*: This is simply a Command-line Interface & Python API wrapper for communicating with [FRED](https://fred.stlouisfed.org/docs/api/fred/), and does not provide any data of its own.

For installation, Command-line usage, and API reference, please visit the [Documentation](https://github.com/zachspar/fred-py-api/wiki/Documentation).


## Features
 - A _very_ intuitive Command-line interface.
 - A modular & simple Python API.
 - A one-to-one mapping of all FRED API endpoints.
 - Very few dependencies (no `pandas`).

## What is FRED?
["Federal Reserve Economic Data is a database maintained by the Research division of the Federal Reserve Bank of St. Louis that has more than 816,000 economic time series from various sources."](https://en.wikipedia.org/wiki/Federal_Reserve_Economic_Data)

## Why build a Command-line interface?
This is the first **fully-featured** (_at the time of writing this_) Command-line interface ever written for FRED. People should not need to write a program in order to interact with FRED; people also should have another option outside of the FRED website to fetch data from FRED.

## Why build another library?
Yes, there are many libraries to choose from when it comes to communicating with FRED. As a matter of fact, you don't even need a library at all! This package serves the purpose of setting you up to receive data from FRED in a matter of seconds. It has no dependencies to `pandas` and does not attempt to process or manipulate the data in any way. This instead allows developers to do what they want, and use any data processing & manipulation technology they like. It has a 1-1 mapping of all the endpoints exposed in the FRED API.

## Disclaimer
This library uses the FRED® API but is not endorsed or certified by the Federal Reserve Bank of St. Louis.
