# Ruby Exercises: Data Analysis

This directory contains two Ruby exercises focused on data analysis and manipulation using arrays and hashes.

---

## Exercise 1: Journalists Analysis

### Overview
Analyze a list of Twitter handles from journalists using array methods and string manipulation.

### File
`00_journalists.rb`

### Objectives

1. **Count total handles** - Get the total number of journalists in the array
2. **Find shortest handle** - Identify the shortest Twitter handle (excluding @)
3. **Count 5-character handles** - How many handles have exactly 5 characters
4. **Count capital letters** - How many handles start with a capital letter (after @)
5. **Sort alphabetically** - Order handles by alphabetical order
6. **Sort by size** - Order handles from smallest to largest character count
7. **Find position** - Locate @epenser in the array
8. **Breakdown by size** - Show distribution of handle lengths

### Key Concepts
- Array iteration and methods
- String manipulation (`.length`, slicing)
- Sorting with `.sort` and `.sort_by`
- `.index` method for finding positions
- Hash creation from array data

### Running the Exercise
```bash
ruby 00_journalists.rb
```

### Expected Output
```
Total handles: 479
Shortest handle: @min (3 characters)
Handles with 5 characters: 51
Handles starting with capital letter: 320

Sorted alphabetically (first 10):
["@ADaboval", "@Alex_Baisand", "@AlexiaEy", ...]

Sorted by size (first 10):
["@min", "@Mnyo", "@bif_o", ...]

Position of @epenser: 471 (index) or 472 (position)

Breakdown by size:
3 characters: 1 handles
4 characters: 12 handles
5 characters: 51 handles
...
```

---

## Exercise 2: Cryptocurrency Analysis

### Overview
Analyze cryptocurrency price data by creating a hash and performing analytical operations on market values.

### File
`01_cryptocurrency.rb`

### Objectives

1. **Create hash** - Associate each cryptocurrency with its price
   ```ruby
   crypto_hash = {Bitcoin: 6558.07, Ethereum: 468.95, XRP: 0.487526, ...}
   ```

2. **Find highest value** - Identify the most expensive cryptocurrency(ies)
3. **Find lowest value** - Identify the cheapest cryptocurrency(ies)
4. **Filter by price** - Find all cryptocurrencies under $6000
5. **Find expensive under threshold** - Most expensive crypto below $6000

### Key Concepts
- Hash creation with symbols as keys
- Iteration with `.each_with_index`
- Hash filtering with `.select`
- Finding min/max values with `.max` and `.min`
- Conditional filtering

### Running the Exercise
```bash
ruby 01_cryptocurrency.rb
```

### Expected Output
```
==================================================
CRYPTOCURRENCY ANALYSIS
==================================================

1. Crypto Hash (first 10):
Bitcoin: 6558.07
Ethereum: 468.95
XRP: 0.487526
...

2. Highest value cryptocurrency(ies):
Bitcoin: $6558.07

3. Lowest value cryptocurrency(ies):
Shiba: $0.00001234

4. Currencies with price below 6000:
Total: 245 cryptocurrencies

5. Most expensive cryptocurrency below 6000:
Ethereum: $4490.72
```

---

## File Structure

```
/home/malik/thp/week2/day4/
├── 00_journalists.rb      # Journalists exercise
├── 01_cryptocurrency.rb    # Cryptocurrency exercise
├── journalists_task_list   # Task reference
└── README.md              # This file
```

---

## Common Ruby Methods Used

### Array Methods
- `.count` - Count elements
- `.min_by { }` - Find minimum by condition
- `.sort` - Sort alphabetically
- `.sort_by { }` - Sort by specific attribute
- `.index()` - Find position of element
- `.each_with_index { }` - Iterate with index

### Hash Methods
- `.select { }` - Filter by condition
- `.values` - Get all values
- `.max` - Find maximum value
- `.min` - Find minimum value
- `.each { }` - Iterate over key-value pairs

### String Methods
- `.length` or `.size` - Get string length
- `[0]` - Access first character
- `.upcase` - Convert to uppercase
- `.match?()` - Pattern matching

---

## Tips for Success

1. **Journalists Exercise**
   - Remember the @ symbol doesn't count as a character
   - Use `.to_sym` to convert strings to symbols
   - Chain methods for cleaner code

2. **Cryptocurrency Exercise**
   - Convert prices to floats with `.to_f`
   - Use symbol keys for cleaner hash syntax
   - Filter before finding max/min for efficiency

---

## Running All Exercises

```bash
cd /home/malik/thp/week2/day4
ruby 00_journalists.rb
ruby 01_cryptocurrency.rb
```
