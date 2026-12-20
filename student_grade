def calculate_grade(mark):

    if mark < 0 or mark > 100:
        return "Invalid Mark"

    elif mark >= 90:
        return "A"

    elif mark >= 80:
        return "B"

    elif mark >= 70:
        return "C"

    elif mark >= 60:
        return "D"

    else:
        return "F (Fail)"


def student_result():

    while True:

        student_name = input("\nEnter Student Name: ")

        try:
            mark = float(input("Enter Student Mark: "))

        except ValueError:
            print("Please enter a valid number!")
            continue

        grade = calculate_grade(mark)

        print("\n----- Student Result -----")
        print("Student Name :", student_name)
        print("Student Mark :", mark)
        print("Student Grade:", grade)
        print("--------------------------")

        choice = input("\nDo you want to enter another student? (yes/no): ")

        if choice.lower() != "yes":
            print("\nThank you! Program Completed.")
            break


# Main Program
student_result()