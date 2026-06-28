# Managed-Resource-Allocation

# 1. Import the connector library
import mysql.connector

# 2. Ask the user for the project's required skill
required_skill = input("Enter the skill required for the project: ")

# 3. Establish the connection to your local MySQL database
mydb = mysql.connector.connect(
    host="localhost", 
    user="navin",      #  local username
    passwd="1234",     #  local password
    database="company_db"
)

# 4. Create the cursor object to execute commands
mycursor = mydb.cursor()

# 5. Execute the SELECT query to find available employees with that skill
query = "SELECT id, name FROM employees WHERE skill = %s AND status = 'Available'"
mycursor.execute(query, (required_skill,))

# 6. Fetch the results
available_employees = mycursor.fetchall()

# 7. Check if anyone was found using an if-else block
if len(available_employees) > 0:
    
    # Loop through to pick the first person (similar to the loop in 1000398678.jpg)
    for employee in available_employees:
        emp_id = employee[0]
        emp_name = employee[1]
        
        print(f"Allocating {emp_name} to the project...")
        
        # 8. Update their status to 'Busy' so they aren't double-booked
        update_query = "UPDATE employees SET status = 'Busy' WHERE id = %s"
        mycursor.execute(update_query, (emp_id,))
        
        # Save the changes permanently
        mydb.commit()
        
        print("Allocation Successful!")
        break # Break out of the loop after allocating the first person
        
else:
    print("No available employees found with that skill.")

# 9. Clean up and close the connection
mydb.close()
