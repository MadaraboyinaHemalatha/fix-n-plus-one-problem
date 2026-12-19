# Fix N+1 Problem

## Problem

The N+1 problem occurs when ORM executes one query for orders and additional queries for each customer's details.

## Solution

Used SQLAlchemy selectinload() to fetch related customer records in batches.

## Result

For 50 orders:

- Before optimization: 51 SELECT queries.
- After optimization: 2 SELECT queries.

## Benefits

- Reduces database queries.
- Improves performance.
- Avoids unnecessary database calls.

## Technology

Python, SQLAlchemy, SQLite.
