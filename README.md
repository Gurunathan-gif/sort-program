# sort-program
the program which is sort aq number series in asending order using python
numbers = [34, 1, 9, 5, 22]

print(f"Original list: {numbers}")

# Sort in ascending order (default)
numbers.sort()
print(f"Sorted in ascending order: {numbers}") # Output: [1, 5, 9, 22, 34]

# Sort in descending order
numbers.sort(reverse=True)
print(f"Sorted in descending order: {numbers}") # Output: [34, 22, 9, 5, 1]
