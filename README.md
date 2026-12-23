
total_classes = 100
attended_classes = 68

percentage = (attended_classes / total_classes) * 100

print("Total Classes:", total_classes)
print("Attended Classes:", attended_classes)
print("Attendance:", percentage, "%")

if percentage >= 75:
    print("Status: Safe")
else:
    shortage = 75 - percentage
    required = 0

    while (attended_classes + required) / (total_classes + required) * 100 < 75:
        required += 1

    print("Status: Attendance Shortage")
    print("Additional Classes Required:", required)
    
