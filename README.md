
List .py
# Start with initial values
my_list = [10, 20, 30, 40]

# Insert 15 and extend with new values
my_list = my_list[:1] + [15] + my_list[1:] + [50, 60, 70]

# Remove last element, sort, and find index of 30
my_list.pop()
my_list.sort()
index_30 = my_list.index(30)

# Output
print("Final list:", my_list)
print("Index of 30:", index_30)
