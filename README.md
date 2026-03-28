# Midterm Activity Program

# Create an empty list
my_list = []

# Generate numbers from 1 to 9 using range and for loop
for x in range(1, 10):   # range(1,10) means 1 to 9
    my_list.append(x)    # add each number to the list

# Print the original list
print("Original list:", my_list)

# Print the length of the list
print("Length of list:", len(my_list))

# Check for unique elements
# (In this case, all numbers are already unique, but we still show the process)
unique_list = []
for num in my_list:
    if num not in unique_list:   # only add if not yet in unique_list
        unique_list.append(num)

print("\nThe list with unique elements only.")
print(unique_list)
