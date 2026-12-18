**Contact Book Project**

Overview
A command-line contact book built with Python. It allows users to add and view contact details, storing them in a local JSON-formatted text file.

Features
- Add a contact with a name, phone number, and email address.
- View all saved contacts.
- Store contact data in contact_info.txt using JSON.
- Keep the menu running until the user chooses Exit.

Technologies Used
- Python
- json module for reading and writing contact data.
- os module to check whether the data file exists.

How It Works
1. load_contacts() checks whether contact_info.txt exists. If it does, it loads and returns the saved contacts; otherwise, it returns an empty list.
2. save_contacts() writes the contact list to the file in readable JSON format.
3. create_contact() collects contact details, adds the new contact to the list, and saves it.
4. read_contact() displays all saved contacts, or a message if no contacts exist.
5. menu() displays the available actions and routes the user's selection.

How to Run
1. Make sure Python 3 is installed.
2. Open the notebook contact_book_project.ipynb in Jupyter Notebook or JupyterLab.
3. Run the notebook cells in order.
4. Use the menu to add or view contacts.
The contact_info.txt file is created when the first contact is saved.

Current Limitations
- Update and Delete appear in the menu but are not implemented yet (pass is used for both options).
- Input validation and duplicate-contact checks are not included.
- The project stores data locally in a text file rather than in a database.
