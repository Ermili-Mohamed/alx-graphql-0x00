# Character GraphQL Queries

This directory contains GraphQL queries to fetch character details from the Rick and Morty API using both individual character queries and paginated character lists.

## Individual Character Queries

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

## Character Page Queries

### Characters Page 1

- **File**: `characters-page-1.graphql`
- **Expected Output**: `characters-page-1-output.json`
- **Characters**: First 20 characters (IDs 1-20)

### Characters Page 2

- **File**: `characters-page-2.graphql`
- **Expected Output**: `characters-page-2-output.json`
- **Characters**: Characters 21-40

### Characters Page 3

- **File**: `characters-page-3.graphql`
- **Expected Output**: `characters-page-3-output.json`
- **Characters**: Characters 41-60

### Characters Page 4

- **File**: `characters-page-4.graphql`
- **Expected Output**: `characters-page-4-output.json`
- **Characters**: Characters 61-80

## Query Structure

### Individual Character Queries

Each individual character query fetches the following fields:

- `id`: Character's unique identifier
- `name`: Character's name
- `status`: Character's current status (Alive, Dead, Unknown)
- `species`: Character's species
- `type`: Character's type/subtype
- `gender`: Character's gender

### Character Page Queries

Each page query fetches the following fields:

- `info`: Pagination information (count, pages, next, prev)
- `results`: Array of characters with:
  - `id`: Character's unique identifier
  - `name`: Character's name
  - `status`: Character's current status
  - `image`: Character's image URL

## API Endpoint

These queries are designed to work with the Rick and Morty GraphQL API:
https://rickandmortyapi.com/graphql

## Usage

You can test these queries by copying the content of any `.graphql` file and pasting it into the GraphQL playground at the API endpoint above.

### Testing Individual Characters

Use the `character(id: ID!)` field to fetch specific character details.

### Testing Character Pages

Use the `characters(page: Int)` field to fetch paginated lists of characters. Each page typically contains 20 characters.
