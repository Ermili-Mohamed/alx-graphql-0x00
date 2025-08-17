# Character GraphQL Queries

This directory contains GraphQL queries to fetch character details from the Rick and Morty API using the `character(id: ID!)` field.

## Queries

### Character ID 1

- **File**: `character-id-1.graphql`
- **Expected Output**: `character-id-1-output.json`
- **Character**: Rick Sanchez

### Character ID 2

- **File**: `character-id-2.graphql`
- **Expected Output**: `character-id-2-output.json`
- **Character**: Morty Smith

### Character ID 3

- **File**: `character-id-3.graphql`
- **Expected Output**: `character-id-3-output.json`
- **Character**: Summer Smith

### Character ID 4

- **File**: `character-id-4.graphql`
- **Expected Output**: `character-id-4-output.json`
- **Character**: Beth Smith

## Query Structure

Each query fetches the following fields for a character:

- `id`: Character's unique identifier
- `name`: Character's name
- `status`: Character's current status (Alive, Dead, Unknown)
- `species`: Character's species
- `type`: Character's type/subtype
- `gender`: Character's gender

## API Endpoint

These queries are designed to work with the Rick and Morty GraphQL API:
https://rickandmortyapi.com/graphql

## Usage

You can test these queries by copying the content of any `.graphql` file and pasting it into the GraphQL playground at the API endpoint above.
