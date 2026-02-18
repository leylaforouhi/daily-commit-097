def multiply_list(numbers):
    result = 1
    for n in numbers:
        result *= n
    return result

if __name__ == "__main__":
    nums = [2, 3, 4]
    print(f"Numbers: {nums}")
    print(f"Product: {multiply_list(nums)}")
