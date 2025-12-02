# Minimum Information about a Radiocarbon Date

This repository holds a standardised and interoperable metadata schema and format for reporting radiocarbon dates, called "Minimum Information about a Radiocarbon Date" (MIAARD).

The aim of this schema is to facilitate the sharing, reuse, and synthesis of radiocarbon date data across different research groups and disciplines.

The schema is written in the 'Linked Open Data Modeling Language' ([LinkML](https://linkml.io)) to allow easy conversion and validation against a variety of formats including JSON Schema, OWL, ShEx, CSV, and others.

## Development

## Set up

1. Clone this repository
2. Install LinkML LinkML installed.

   - With conda

   ```bash
   conda env create -f environment.yml
   conda activate miaard-linkml
   ```

   - With Pip

   ```bash
   pipx install linkml==1.9.5
   ```

## Testing

1. Lint the schema

   ```bash
   linkml lint src/schema/miaard.yaml  --validate
   ```

2. Run tests

   ```bash
   for i in examples/*; do
        if
       echo "TESTING: $i"; linkml validate -s src/schema/miaard.yaml $i;
       echo "";
   done
   ```
