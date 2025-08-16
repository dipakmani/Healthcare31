# -------------------------------
# Fact_Operations Table Generator (linked with Fact_Visits)
# -------------------------------

import pandas as pd
import random
from datetime import datetime, timedelta

# -------------------------------
# Helper Functions
# -------------------------------
def random_date(start, end):
    """Generate a random date between start and end"""
    delta = end - start
    random_days = random.randint(0, delta.days)
    return start + timedelta(days=random_days)

def random_choice(choices):
    return random.choice(choices)

# -------------------------------
# Configuration
# -------------------------------
num_records = 500000  # 5 lakh records
batch_size = 50000    # write in batches for memory efficiency
start_date = datetime(2020, 1, 1)
end_date = datetime(2025, 12, 31)

# Sample dimension IDs
patients = list(range(1, 5001))         # 5k patients
doctors = list(range(1, 201))           # 200 doctors
procedures = list(range(1, 51))         # 50 procedures
hospitals = list(range(1, 21))          # 20 hospitals
departments = list(range(1, 31))        # 30 departments
equipments = list(range(1, 101))        # 100 equipments
visit_ids = list(range(1, 500001))      # assume Fact_Visits has 5 lakh records

# -------------------------------
# Fact_Operations Row Function
# -------------------------------
def generate_fact_operations(idx):
    visit_id = random_choice(visit_ids)  # link to Fact_Visits
    operation_date = random_date(start_date, end_date)
    recovery_days = random.randint(3,14)
    discharge_date = operation_date + timedelta(days=recovery_days)
    
    return {
        "Operation_ID": idx,
        "Visit_ID": visit_id,                     # FK to Fact_Visits
        "Patient_ID": random_choice(patients),
        "Doctor_ID": random_choice(doctors),
        "Procedure_ID": random_choice(procedures),
        "Hospital_ID": random_choice(hospitals),
        "Department_ID": random_choice(departments),
        "Operation_Date": operation_date.strftime("%Y-%m-%d"),
        "Equipment_ID": random_choice(equipments),
        "Operation_Duration_Minutes": random.randint(60, 240),
        "Operation_Cost": random.randint(10000, 50000),
        "Anesthesia_Type": random_choice(["General", "Local", "Regional"]),
        "Blood_Transfusion_Required": random_choice(["Yes", "No"]),
        "Outcome_Status": random_choice(["Successful", "Complications", "Failed"]),
        "Recovery_Time_Days": recovery_days,
        "Discharge_Date": discharge_date.strftime("%Y-%m-%d")
    }

# -------------------------------
# Batch CSV Writing
# -------------------------------
def write_fact_operations_csv(filename):
    chunks = num_records // batch_size
    for i in range(chunks):
        data = [generate_fact_operations(j + i*batch_size) for j in range(batch_size)]
        df = pd.DataFrame(data)
        if i == 0:
            df.to_csv(filename, index=False, mode='w')
        else:
            df.to_csv(filename, index=False, mode='a', header=False)
        print(f"Written batch {i+1}/{chunks} to {filename}")

# -------------------------------
# Generate Fact_Operations Table
# -------------------------------
print("Generating Fact_Operations table with 5 lakh records...")
write_fact_operations_csv("Fact_Operations.csv")
print("Fact_Operations table generated successfully!")
