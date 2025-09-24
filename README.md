# Library Management System (PostgreSQL)

This README documents all SQL commands for the LibraryDB project and
provides instructions for running them in pgAdmin or psql.

## 1. Database Setup

``` sql
CREATE DATABASE LibraryDB;
\c LibraryDB;
```

## 2. Table Creation

``` sql
CREATE TABLE authors (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  nationality TEXT,
  birth_year INT,
  death_year INT
);

CREATE TABLE books (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  author_id INT NOT NULL REFERENCES authors(id) ON DELETE CASCADE,
  genres TEXT[] DEFAULT ARRAY[]::TEXT[],
  published_year INT,
  available BOOLEAN DEFAULT TRUE
);

CREATE TABLE patrons (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  borrowed_books INT[] DEFAULT ARRAY[]::INT[]
);
```

## 3. Sample Data Inserts

``` sql
-- Authors
INSERT INTO authors (id, name, nationality, birth_year, death_year) VALUES
(1, 'George Orwell', 'British', 1903, 1950),
(2, 'Harper Lee', 'American', 1926, 2016),
...
(10, 'J.R.R. Tolkien', 'British', 1892, 1973);

-- Books
INSERT INTO books (id, title, author_id, genres, published_year, available) VALUES
(1, '1984', 1, ARRAY['Dystopian', 'Political Fiction'], 1949, TRUE),
...
(10, 'The Hobbit', 10, ARRAY['Fantasy'], 1937, TRUE);

-- Patrons
INSERT INTO patrons (id, name, email, borrowed_books) VALUES
(1, 'Alice Johnson', 'alice@example.com', ARRAY[]::INT[]),
...
(10, 'Jack Anderson', 'jack@example.com', ARRAY[7,8]);
```

## 4. Queries

-   Get all books:

``` sql
SELECT b.*, a.name AS author_name FROM books b JOIN authors a ON b.author_id = a.id;
```

-   Get a book by title:

``` sql
SELECT * FROM books WHERE LOWER(title) = LOWER('1984');
```

-   Books by a specific author:

``` sql
SELECT b.* FROM books b JOIN authors a ON b.author_id = a.id
WHERE LOWER(a.name) = LOWER('George Orwell');
```

-   Available books:

``` sql
SELECT * FROM books WHERE available = TRUE;
```

## 5. Update Operations

-   Mark book as borrowed:

``` sql
UPDATE books SET available = FALSE WHERE id = 1;
UPDATE patrons SET borrowed_books = array_append(borrowed_books, 1) WHERE id = 2;
```

-   Add genre:

``` sql
UPDATE books SET genres = ARRAY(SELECT DISTINCT unnest(genres || ARRAY['New Genre'])) WHERE id = 2;
```

## 6. Delete Operations

``` sql
DELETE FROM books WHERE LOWER(title) = LOWER('The Hobbit');
DELETE FROM authors WHERE id = 10;
```

## 7. Advanced Queries

``` sql
SELECT * FROM books WHERE published_year > 1950;
SELECT * FROM authors WHERE nationality ILIKE 'American';
UPDATE books SET available = TRUE;
SELECT * FROM books WHERE available = TRUE AND published_year > 1950;
SELECT * FROM authors WHERE name ILIKE '%George%';
UPDATE books SET published_year = published_year + 1 WHERE published_year = 1869;
```

## 8. Running Queries

### Using pgAdmin

1.  Open pgAdmin and connect to your PostgreSQL server.
2.  Right-click Databases → Create → Database → name it `LibraryDB`.
3.  Open Query Tool, paste the SQL commands from this README or from
    `library_setup.sql`.
4.  Run the script (lightning icon).

### Using psql

1.  Open **SQL Shell (psql)**.
2.  Connect: `psql -U postgres -d LibraryDB`.
3.  Run a file: `\i /path/to/library_setup.sql` or paste commands
    directly.

