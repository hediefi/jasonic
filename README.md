# Jasonic

A command-line JSON-like data management system developed in Java.

## Overview

Jasonic is a command-line data management system that allows users to create custom data types, insert records, search data using conditions, update records, and delete records.

The project implements custom command parsing, data validation, type checking, conditional evaluation, and in-memory data management.

## Features

- Create custom data types
- Insert records
- Search records
- Update records
- Delete records
- Required field validation
- Unique field validation
- Data type validation
- Conditional queries
- List inclusion queries
- Multiple comparison operators
- Date and time handling
- Custom command parsing
- Formatted search results
- Error handling and input validation

## Supported Data Types

The system supports the following data types:

- `int`
- `string`
- `dbl`
- `bool`
- `list`
- `time`
- `object`

## Supported Commands

### Create

Creates a new custom data type and defines its fields, data types, and validation rules.

create student {"name":{"type":"string","required":true},"age":{"type":"int","required":true}}

### Insert

Inserts a new record into an existing data type.

insert student {"name":"Ali","age":20}

The system validates field names, data types, required fields, and unique fields before inserting a record.

### Search

Searches stored records using conditions and comparison operators.

search student

Supported comparison operators include:

=
!=
>
<
>=
<=

The system also supports `include` conditions for list fields.

### Update

Updates records that match specified conditions.

update student(age > 18) {"name":"Updated Name"}

### Delete

Deletes records based on specified conditions.

delete student(age < 18)

## Main Concepts

This project demonstrates the use of:

* Object-oriented programming
* Java Collections Framework
* `HashMap`
* `ArrayList`
* String processing
* Regular expressions
* Custom command parsing
* Data validation
* Type checking
* Conditional evaluation
* Date and time handling
* In-memory data management

## Technologies

* Java
* Java Collections Framework
* Regular Expressions
* Java Time API

## Project Structure

jasonic/
│
├── README.md
├── .gitignore
└── src/
    └── Jasonic.java

## How It Works

The application runs as a command-line interface and continuously accepts commands from the user.

The supported command flow is:

Create Type
     ↓
Insert Data
     ↓
Search Data
     ↓
Update Data
     ↓
Delete Data

The system keeps the created data types and their records in memory while the application is running.

## Data Validation

The system performs several validation checks, including:

* Invalid command detection
* Invalid field definitions
* Duplicate field detection
* Invalid data type detection
* Required field validation
* Unique field validation
* Invalid value validation
* Type mismatch detection
* Invalid query condition detection

## Query and Condition Handling

Search and update operations support conditional expressions using comparison operators such as:

=
!=
>
<
>=
<=

The system can evaluate expressions based on field values and supports different value types including integers, strings, booleans, and date-time values.

## Limitations

The current implementation stores all data in memory, so records are not persisted after the application is terminated.

The project is implemented as a command-line application and does not currently include a graphical user interface or external database.

## Future Improvements

* Persistent database storage
* JSON file export and import
* More advanced query operators
* Improved parser architecture
* Graphical user interface
* Better modularization of the codebase
* Persistent data management

rt`, `search`, `update`, `delete` و validationهای مختلف. :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}
```
