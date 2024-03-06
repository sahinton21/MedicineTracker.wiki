## user
This contains the information of all the patients in our relational database. They contain attributes for showing a patient's very basic information.
* userID - Integer type that is the primary key for this object. It is not null and helps us link a patient to their medicines.
* username - Varchar or string that we will use to refer to the patient with. This is how they are going to log in by entering their username.
* age - Integer type that is just the age value. If we had a date of birth this could be replaced by using the current date - date of birth.
* gender - Varchar or string that refers to the patient's gender. I just put in some basic characters M, F, and X. You could put in whole strings if you prefer.
* weight - Integer type that is the patient's weight. I did not do height since that value would be annoying to contain and process from inches to feet and inches.
* hpc - Varchar or string that refers to the patient's healthcare provider. I just entered a doctor's name for this value. If hpcs did get their own table and you could have many hpcs this column would be deleted and we would just use a foreign key to access values.

## meds
This table has information on a bunch of medicines. These are almost all prescriptions except I do not know what a prescription looks like. It should probably have information on how long they have to be used or number of pills you must take. These relate to users by a foreign key to the userID.
* medicineID - Integer type, primary key, and not null. This is the way we can differentiate different prescriptions
* patientID - Integer that is a foreign key from medicine to a patient. Whenever a prescription is made we should insert the medicine with the user's userID. 
* name - Varchar or string that is the name of the medicine. Just used for displaying the medicine
* amount - Integer value for the milligram (mg) amount that is contained in one capsule or pill. 