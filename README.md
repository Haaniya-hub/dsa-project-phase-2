#include <iostream>
#include <limits>
#include <string>

using namespace std;

//------Doctor Module------

//Node structure represnt a single doctor in doubly linkedlist
struct Doctor {
    int doctorID;
    string name;
    string specialization;
    string contact;

    double fee;
    Doctor* next;   //pointer to the next doctor node
    Doctor* prev;   //pointer to the previous doctor node

    //Constructor to initialize doctor fields and pointers
    Doctor(int id, string dName, string dSpec, string dContact, double dFee = 2500.0) {
        doctorID = id;
        name = dName;
        specialization = dSpec;
        contact = dContact;
        fee = (dFee < 0) ? 2500.0 : dFee;

        next = NULL;
        prev = NULL;
    }
};

//BST node indexing doctor records by doctorID
struct DoctorBSTNode {
    int doctorID;
    Doctor* doctor;
    DoctorBSTNode* left;
    DoctorBSTNode* right;

    DoctorBSTNode(Doctor* d) {
        doctorID = d->doctorID;
        doctor = d;
        left = NULL;
        right = NULL;
    }
};

//Manage doctor records dynamically using doubly linkedlist + BST index
class DoctorManagement {
private:
    Doctor* head;   //first doctor node in list
    Doctor* tail;    //last doctor node in list
    DoctorBSTNode* root; //root of BST indexed by doctorID
    int nextId;

    //BST insert: smaller doctorID goes left, larger goes right
    DoctorBSTNode* insertBST(DoctorBSTNode* node, Doctor* d) {
        if (node == NULL) {
            return new DoctorBSTNode(d);
        }

        if (d->doctorID < node->doctorID) {
            node->left = insertBST(node->left, d);
        } else if (d->doctorID > node->doctorID) {
            node->right = insertBST(node->right, d);
        }

        return node;
    }

    //BST search by doctorID
    DoctorBSTNode* searchBST(DoctorBSTNode* node, int id) const {
        if (node == NULL || node->doctorID == id) {
            return node;
        }

        if (id < node->doctorID) {
            return searchBST(node->left, id);
        }

        return searchBST(node->right, id);
    }

    //Smallest node in right subtree (inorder successor)
    DoctorBSTNode* findMinBST(DoctorBSTNode* node) const {
        DoctorBSTNode* current = node;
        while (current != NULL && current->left != NULL) {
            current = current->left;
        }
        return current;
    }

    //BST delete: handles 0, 1, and 2 children
    DoctorBSTNode* deleteBST(DoctorBSTNode* node, int id) {
        if (node == NULL) {
            return NULL;
        }

        if (id < node->doctorID) {
            node->left = deleteBST(node->left, id);
        } else if (id > node->doctorID) {
            node->right = deleteBST(node->right, id);
        } else {
            if (node->left == NULL) {
                DoctorBSTNode* temp = node->right;
                delete node;
                return temp;
            }

            if (node->right == NULL) {
                DoctorBSTNode* temp = node->left;
                delete node;
                return temp;
            }

            DoctorBSTNode* succ = findMinBST(node->right);
            node->doctorID = succ->doctorID;
            node->doctor = succ->doctor;
            node->right = deleteBST(node->right, succ->doctorID);
        }

        return node;
    }

    //Inorder traversal: Left -> Root -> Right (sorted by doctorID)
    void inorderBST(DoctorBSTNode* node) const {
        if (node == NULL) {
            return;
        }

        inorderBST(node->left);

        Doctor* d = node->doctor;
        cout << "\nID: " << d->doctorID << endl;
        cout << "\nName: " << d->name << endl;
        cout << "\nSpecilization: " << d->specialization << endl;
        cout << "\nContact: " << d->contact << endl;
        cout << "\n Fee: " << d->fee << endl;

        inorderBST(node->right);
    }

    //Frees BST index nodes only; Doctor records are freed from DLL
    void clearBST(DoctorBSTNode* node) {
        if (node == NULL) {
            return;
        }

        clearBST(node->left);
        clearBST(node->right);
        delete node;
    }

public:
    DoctorManagement() {
        head = NULL;
        tail = NULL;
        root = NULL;
        nextId = 1;
    }

    bool isEmpty() const {
        return head == NULL;
    }

    //Search doctor using BST
    Doctor* findDoctor(int id) const {
        DoctorBSTNode* found = searchBST(root, id);
        if (found == NULL) {
            return NULL;
        }
        return found->doctor;
    }

    //Insert new doctor at end of doubly linked list and index in BST
    int insertDoctor(string name, string specialization, string contact, double fee = 2500.0) {
        if (fee < 0) {
            fee = 2500.0;
        }

        int assignedId = nextId++;
        Doctor* newDoctor = new Doctor(assignedId, name, specialization, contact, fee);

        if (head == NULL) {
            head = tail = newDoctor;
        } else {
            tail->next = newDoctor;
            newDoctor->prev = tail;
            tail = newDoctor;
        }

        root = insertBST(root, newDoctor);
        return assignedId;
    }

    //Update function using BST lookup
    bool updateDoctorById(int id, string newName, string newSpec, string newContact) {
        Doctor* target = findDoctor(id);
        if (target == NULL) {
            return false;
        }
        target->name = newName;
        target->specialization = newSpec;
        target->contact = newContact;
        return true;
    }

    bool updateDoctorFeeById(int id, double newFee) {
        if (newFee < 0) {
            return false;
        }

        Doctor* target = findDoctor(id);
        if (target == NULL) {
            return false;
        }

        target->fee = newFee;
        return true;
    }

    //Delete doctor node by id from both BST and doubly linked list
    bool deleteDoctorById(int id) {
        if (isEmpty()) {
            return false;
        }

        Doctor* current = findDoctor(id);
        if (current == NULL) {
            return false;
        }

        root = deleteBST(root, id);

        if (current == head && current == tail) {   //only one node in the list
            head = NULL;
            tail = NULL;
        } else if (current == head) {   //deleting head node
            head = head->next;
            if (head != NULL) {
                head->prev = NULL;
            }
        } else if (current == tail) {   //deleting tail node
            tail = tail->prev;
            if (tail != NULL) {
                tail->next = NULL;
            }
        } else {   //deleting node from middle
            current->prev->next = current->next;
            current->next->prev = current->prev;
        }

        delete current;
        return true;
    }

    //Traverses and display all doctors records from DLL
    void displayDoctors() const {
        if (isEmpty()) {
            cout << "\n No Doctor record found\n";
            return;
        }

        Doctor* current = head;
        cout << "\n -----All Doctor Records------\n";

        while (current != NULL) {
            cout << "\nID: " << current->doctorID << endl;
            cout << "\nName: " << current->name << endl;
            cout << "\nSpecilization: " << current->specialization << endl;
            cout << "\nContact: " << current->contact << endl;
            cout << "\n Fee: " << current->fee << endl;

            current = current->next;
        }
    }

    //Displays doctors in sorted doctorID order using BST inorder traversal
    void displaySortedDoctors() const {
        if (root == NULL) {
            cout << "\n No Doctor record found\n";
            return;
        }

        cout << "\n Doctors Sorted by ID (BST Inorder)\n";
        inorderBST(root);
    }

    //Free BST index nodes and all dynamically allocated doctor nodes
    ~DoctorManagement() {
        clearBST(root);
        root = NULL;

        Doctor* current = head;
        while (current != NULL) {
            Doctor* temp = current;
            current = current->next;
            delete temp;
        }

        head = NULL;
        tail = NULL;
    }
};

namespace {
void clearInvalidInput() {
    cin.clear();
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
}
}

void doctorModuleMenu(DoctorManagement& doctorSystem) {
    int choice;
    do {
        cout << "\n        Doctor Management Menu       \n";
        cout << "1. Insert Doctor \n";
        cout << "2. Searh Doctor  \n";
        cout << "3. Update Doctor \n";
        cout << "4. Delete Doctor \n";
        cout << "5. Display all Doctors \n";
        cout << "6. Display Doctors Sorted by ID (BST) \n";
        cout << "0. Back to Main Menu or Exit \n";

        cout << "\n Enter choice : ";
        cin >> choice;

        if (cin.fail()) {
            clearInvalidInput();
            cout << "Invalid input, Pleaze enter a number\n";
            continue;
        }

        if (choice == 1) {
            string name, specialization, contact;
            double fee;

            cin.ignore(numeric_limits<streamsize>::max(), '\n');

            cout << " Enter Doctor Name: ";
            getline(cin, name);

            cout << "Enter Specialization: ";
            getline(cin, specialization);

            cout << " Enter contact: ";
            getline(cin, contact);

            cout << "Enter consultation fee: ";
            cin >> fee;

            if (cin.fail()) {
                clearInvalidInput();
                fee = 2500.0;
                cout << "Invalid fee input, Defaulting fee to 2500 \n";
            } else if (fee < 0) {
                fee = 2500.0;
                cout << "Fee cannot be negative, Defaulting fee to 2500 \n";
            }

            int createdId = doctorSystem.insertDoctor(name, specialization, contact, fee);
            cout << "\nDoctor added successfully";
            cout << "\nID Assigned :" << createdId;
        } else if (choice == 2) {
            int id;
            cout << "\nEnter Doctor ID to search: ";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << "Invalid id ,pleaze enter a number \n";
                continue;
            }

            Doctor* d = doctorSystem.findDoctor(id);
            if (d != NULL) {
                cout << "\nFound ID: " << d->doctorID;
                cout << "\nName: " << d->name;
                cout << "\nSpecialization: " << d->specialization;
                cout << "\nContact: " << d->contact;
                cout << "\nFee: " << d->fee;
                cout << "\n";
            } else {
                cout << "Doctor with ID " << id << "not found.\n";
            }
        } else if (choice == 3) {
            int id;
            cout << "Enter Doctor ID to Update: ";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << "Invalid ID, pleaze enter a number.\n";
                continue;
            }

            Doctor* target = doctorSystem.findDoctor(id);
            if (target == NULL) {
                cout << "Doctor with ID " << id << "not found.\n";
            } else {
                int upChoice;
                cout << "\nWhat do you want to update?\n";
                cout << "1. Name\n";
                cout << "2. Specialization\n";
                cout << "3. Contact\n";
                cout << "4. Fee\n";
                cout << "5. All(Name, Specialization, Contact, Fee)\n";

                cout << "Enter choice: ";
                cin >> upChoice;

                if (cin.fail()) {
                    clearInvalidInput();
                    cout << "Invalid choice\n";
                    continue;
                }

                string newName = target->name;
                string newSpec = target->specialization;
                string newContact = target->contact;
                double newFee = target->fee;

                if (upChoice == 1) {
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "\nEnter new name: ";
                    getline(cin, newName);

                    doctorSystem.updateDoctorById(id, newName, newSpec, newContact);
                    cout << "Name updated\n";
                } else if (upChoice == 2) {
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');

                    cout << "Enter new specialization: ";
                    getline(cin, newSpec);
                    doctorSystem.updateDoctorById(id, newName, newSpec, newContact);
                    cout << "Specialization updated\n";
                } else if (upChoice == 3) {
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Enter new contact: ";
                    getline(cin, newContact);
                    doctorSystem.updateDoctorById(id, newName, newSpec, newContact);
                    cout << "Contact updated\n";
                } else if (upChoice == 4) {
                    cout << "Enter new fee: ";
                    cin >> newFee;
                    if (cin.fail()) {
                        clearInvalidInput();
                        cout << "Invalid fee\n";
                        continue;
                    }
                    if (newFee < 0) {
                        cout << "Fee cannot be negative\n";
                        continue;
                    }

                    doctorSystem.updateDoctorFeeById(id, newFee);
                    cout << "Fee updated\n";
                } else if (upChoice == 5) {
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Enter new name: ";
                    getline(cin, newName);

                    cout << "Enter new specialization: ";
                    getline(cin, newSpec);

                    cout << "Entre new contact: ";
                    getline(cin, newContact);

                    cout << "Enter new fee: ";
                    cin >> newFee;

                    if (cin.fail()) {
                        clearInvalidInput();
                        cout << "Invalid fee \n";
                        continue;
                    }
                    if (newFee < 0) {
                        cout << "Fee cannot be negative \n";
                        continue;
                    }

                    if (doctorSystem.updateDoctorById(id, newName, newSpec, newContact) &&
                        doctorSystem.updateDoctorFeeById(id, newFee)) {
                        cout << "All details updated\n";
                    }
                } else {
                    cout << "Invalid update option\n";
                }
            }
        } else if (choice == 4) {
            int id;
            cout << "Enter Doctor ID to Delete: ";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << "Invalid ID , pleaze enter a number.\n";
                continue;
            }

            if (doctorSystem.deleteDoctorById(id)) {
                cout << "Doctor deleted successfully.\n";
            } else {
                cout << "Doctor not found or list is empty.\n";
            }
        } else if (choice == 5) {
            doctorSystem.displayDoctors();
        } else if (choice == 6) {
            doctorSystem.displaySortedDoctors();
        } else if (choice == 0) {
            cout << "Exiting Doctor Module\n";
        } else {
            cout << "Invalid choice, Try again.\n";
        }

    } while (choice != 0);
}

//======================================================
//MODULE 3: PATIENT MANAGEMENT ( SINGLY LINKED LIST + BST)
//======================================================

//Node structure representing a single patient in the singly linked list
struct Patient {
    int id;
    string name;
    int age;
    string disease;
    Patient* next;  //Pointer to the next patient node

    //Constructor to initialize patient fields
    Patient(int pId, string pName, int pAge, string pDisease) {
        id = pId;
        name = pName;
        age = pAge;
        disease = pDisease;
        next = NULL;
    }
};

//BST node indexing patient records by id
struct PatientBSTNode {
    int id;
    Patient* patient;
    PatientBSTNode* left;
    PatientBSTNode* right;

    PatientBSTNode(Patient* p) {
        id = p->id;
        patient = p;
        left = NULL;
        right = NULL;
    }
};

//Manages patient records dynamically using singly linked list + BST index
class PatientLinkedList {
private:
    Patient* head;        //First patient node in the list
    PatientBSTNode* root; //Root of BST indexed by patient id
    int nextId;           //Auto-incrementing ID generator for new patients

    //BST insert: smaller id goes left, larger goes right
    PatientBSTNode* insertBST(PatientBSTNode* node, Patient* p) {
        if (node == NULL) {
            return new PatientBSTNode(p);
        }

        if (p->id < node->id) {
            node->left = insertBST(node->left, p);
        } else if (p->id > node->id) {
            node->right = insertBST(node->right, p);
        }

        return node;
    }

    //BST search by patient id
    PatientBSTNode* searchBST(PatientBSTNode* node, int id) const {
        if (node == NULL || node->id == id) {
            return node;
        }

        if (id < node->id) {
            return searchBST(node->left, id);
        }

        return searchBST(node->right, id);
    }

    //Smallest node in right subtree (inorder successor)
    PatientBSTNode* findMinBST(PatientBSTNode* node) const {
        PatientBSTNode* curr = node;
        while (curr != NULL && curr->left != NULL) {
            curr = curr->left;
        }
        return curr;
    }

    //BST delete: handles 0, 1, and 2 children
    PatientBSTNode* deleteBST(PatientBSTNode* node, int id) {
        if (node == NULL) {
            return NULL;
        }

        if (id < node->id) {
            node->left = deleteBST(node->left, id);
        } else if (id > node->id) {
            node->right = deleteBST(node->right, id);
        } else {
            if (node->left == NULL) {
                PatientBSTNode* temp = node->right;
                delete node;
                return temp;
            }

            if (node->right == NULL) {
                PatientBSTNode* temp = node->left;
                delete node;
                return temp;
            }

            PatientBSTNode* succ = findMinBST(node->right);
            node->id = succ->id;
            node->patient = succ->patient;
            node->right = deleteBST(node->right, succ->id);
        }

        return node;
    }

    //Inorder traversal: Left -> Root -> Right (sorted by patient id)
    void inorderBST(PatientBSTNode* node) const {
        if (node == NULL) {
            return;
        }

        inorderBST(node->left);

        Patient* p = node->patient;
        cout << "ID : " << p->id
             << " | Name : " << p->name
             << " | Age : " << p->age
             << " | Disease : " << p->disease << "\n";

        inorderBST(node->right);
    }

    //Frees BST index nodes only; Patient records are freed from singly linked list
    void clearBST(PatientBSTNode* node) {
        if (node == NULL) {
            return;
        }

        clearBST(node->left);
        clearBST(node->right);
        delete node;
    }

public:
    //Initializes an empty singly linked list and BST index
    PatientLinkedList() {
        head = NULL;
        root = NULL;
        nextId = 1;
    }

    //Frees all dynamically allocated BST and patient nodes
    ~PatientLinkedList() {
        clearBST(root);
        root = NULL;

        Patient* curr = head;
        while (curr != NULL) {
            Patient* temp = curr;
            curr = curr->next;
            delete temp;
        }
        head = NULL;
    }

    // Checks if a patient ID already exists using BST search
    bool idExists(int id) const {
        return searchBST(root, id) != NULL;
    }

    //Appends a new patient node at the end of the singly linked list and indexes in BST
    bool addPatient(string name, int age, string disease) {
        Patient* newNode = new Patient(nextId, name, age, disease);
        nextId++;

        if (head == NULL) {
            head = newNode;
            root = insertBST(root, newNode);
            return true;
        }

        Patient* curr = head;
        while (curr->next != NULL) {
            curr = curr->next;
        }

        curr->next = newNode;
        root = insertBST(root, newNode);
        return true;
    }

    //Searches for a patient by Id using BST
    Patient* searchPatient(int id) const {
        PatientBSTNode* found = searchBST(root, id);
        if (found == NULL) {
            return NULL;
        }
        return found->patient;
    }

    //Update patient name , age , disease by ID using BST lookup
    bool updatePatientById(int id, string newName, int newAge, string newDisease) {
        Patient* target = searchPatient(id);
        if (target == NULL) {
            return false;
        }

        target->name = newName;
        target->age = newAge;
        target->disease = newDisease;
        return true;
    }

    //Delete a patient node by ID from both BST and singly linked list
    bool deletePatientById(int id) {
        if (head == NULL) {
            return false;
        }

        Patient* target = searchPatient(id);
        if (target == NULL) {
            return false;
        }

        root = deleteBST(root, id);

        //Case 1: Target node is at the head
        if (head->id == id) {
            Patient* temp = head;
            head = head->next;
            delete temp;
            return true;
        }

        //Case 2: Target node is after head
        Patient* prev = head;
        Patient* curr = head->next;
        while (curr != NULL) {
            if (curr->id == id) {
                prev->next = curr->next;
                delete curr;
                return true;
            }
            prev = curr;
            curr = curr->next;
        }

        return false;
    }

    //Traverses and prints all patients records from head to end
    void traversePatients() const {
        if (head == NULL) {
            cout << " No patient records found ( list is empty ).\n";
            return;
        }

        Patient* curr = head;
        cout << "\n---Patient Records---\n";
        while (curr != NULL) {
            cout << "ID : " << curr->id
                 << " | Name : " << curr->name
                 << " | Age : " << curr->age
                 << " | Disease : " << curr->disease << "\n";
            curr = curr->next;
        }
    }

    //Displays all patients sorted by id using BST inorder traversal
    void displaySortedPatients() const {
        if (root == NULL) {
            cout << " No patient records found ( list is empty ).\n";
            return;
        }

        cout << "\n---Patient Records Sorted by ID (BST Inorder)---\n";
        inorderBST(root);
    }
};

//Interactive menu for Patient Management Operations
void PatientModuleMenu(PatientLinkedList& patients) {
    int choice;

    do {
        cout << "\n==========PATIENT MODULE MENU ========== \n";
        cout << "1.Add Patient (Auto ID )\n";
        cout << "2.Search Patient by ID \n";
        cout << "3.Update Patient by ID \n";
        cout << "4.Delete Patient by ID \n";
        cout << "5.Display All Patients (Traversal )\n";
        cout << "6.Display Patients Sorted by ID (BST)\n";
        cout << "0.Back to the main menu / Exit\n";
        cout << "Enter choice :";
        cin >> choice;

        if (cin.fail()) {
            clearInvalidInput();
            cout << " Invalid input ! Please enter a number .\n";
            continue;
        }

        if (choice == 1) {
            string name, disease;
            int age;

            cin.ignore();
            cout << "Enter Name :";
            getline(cin, name);

            cout << "Enter Age : ";
            cin >> age;
            if (cin.fail()) {
                clearInvalidInput();
                cout << "Invalid age ! Please enter a number \n";
                continue;
            }
            if (age <= 0) {
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Age must be greater than 0 \n";
                continue;
            }
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Enter Disease :";
            getline(cin, disease);

            if (patients.addPatient(name, age, disease)) {
                cout << "Patient added successfully !\n";
            } else {
                cout << "Failed to add patient \n";
            }
        } else if (choice == 2) {
            int id;
            cout << "Enter PAtient ID to Search :";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << "Invalid Id ! Please enter a number \n";
                continue;
            }

            Patient* p = patients.searchPatient(id);
            if (p != NULL) {
                cout << "Found -> ID : " << p->id
                     << " | Name : " << p->name
                     << " | Age : " << p->age
                     << " | Disease : " << p->disease << "\n";
            } else {
                cout << "PAtient with ID " << id << " not found \n";
            }
        } else if (choice == 3) {
            int id;
            cout << " Enter Patient Id to update : ";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << " Invalid ID ! Please enter a number \n";
                continue;
            }

            Patient* target = patients.searchPatient(id);
            if (target == NULL) {
                cout << " Patient with ID " << id << " not found \n ";
            } else {
                int upChoice;
                cout << " \n What you want to update ? \n";
                cout << " 1. Name\n";
                cout << " 2. Age\n";
                cout << " 3. Disease\n";
                cout << " 4. All (Name , Age , Disease )\n";
                cout << " Enter choice :";
                cin >> upChoice;

                if (cin.fail()) {
                    clearInvalidInput();
                    cout << "Invalid choice !\n";
                    continue;
                }

                if (upChoice == 1) {
                    cin.ignore();
                    cout << " Enter new name : ";
                    getline(cin, target->name);
                    cout << "Name updated !\n";
                } else if (upChoice == 2) {
                    int newAge;
                    cout << "Enter new age :";
                    cin >> newAge;
                    if (cin.fail()) {
                        clearInvalidInput();
                        cout << " Invalid age ! Please enter a number \n";
                        continue;
                    }
                    if (newAge <= 0) {
                        cout << " Age must be greater than 0 \n";
                        continue;
                    }
                    target->age = newAge;
                    cout << "Age updated ! \n";
                } else if (upChoice == 3) {
                    cin.ignore();
                    cout << "Enter  new disease :";
                    getline(cin, target->disease);
                    cout << " Disease updated ! \n";
                } else if (upChoice == 4) {
                    string newName, newDisease;
                    int newAge;

                    cin.ignore();
                    cout << " Enter new name :";
                    getline(cin, newName);

                    cout << " Enter new age :";
                    cin >> newAge;
                    if (cin.fail()) {
                        clearInvalidInput();
                        cout << " Invalid age ! Please enter a number \n";
                        continue;
                    }
                    if (newAge <= 0) {
                        cout << " Age must be greater than 0 \n ";
                        continue;
                    }

                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << " Enter new disease : ";
                    getline(cin, newDisease);

                    if (patients.updatePatientById(id, newName, newAge, newDisease)) {
                        cout << "All details updated ! \n";
                    }
                } else {
                    cout << "Invalid update option ! \n";
                }
            }
        } else if (choice == 4) {
            int id;
            cout << "enter Patient ID to delete : ";
            cin >> id;

            if (cin.fail()) {
                clearInvalidInput();
                cout << " Invalid ID ! Please enter a number \n ";
                continue;
            }

            if (patients.deletePatientById(id)) {
                cout << " Patient Deleted successfully \n";
            } else {
                cout << " Patient not found \n ";
            }
        } else if (choice == 5) {
            patients.traversePatients();
        } else if (choice == 6) {
            patients.displaySortedPatients();
        } else if (choice == 0) {
            cout << " Exiting Patient Module ..\n";
        } else {
            cout << " Invalid choice ! Try again \n ";
        }

    } while (choice != 0);
}

// =========================================================
// MODULE 2: APPOINTMENT MANAGEMENT (QUEUE + BST)
// =========================================================

// Node structure storing appointment details along with linked patient & doctor info
struct Appointment {
    int appointmentID;
    int patientID;
    string patientName;
    string patientDisease;
    int doctorID;
    string doctorSpecialization;
    string day;
    string time;
    double fee;
    Appointment* next; // Pointer to next appointment in FIFO queue

    // Constructor to initialize all appointment fields
    Appointment(int appId, int pId, const string& pName, const string& pDisease,
                int dId, const string& dSpec, const string& appDay,
                const string& appTime, double appFee)
        : appointmentID(appId),
          patientID(pId),
          patientName(pName),
          patientDisease(pDisease),
          doctorID(dId),
          doctorSpecialization(dSpec),
          day(appDay),
          time(appTime),
          fee(appFee),
          next(NULL) {}
};

// BST for fast Appointment lookup by appointmentID
struct AppointmentBSTNode {
    int appointmentID;
    Appointment* appPtr;
    AppointmentBSTNode* left;
    AppointmentBSTNode* right;

    AppointmentBSTNode(int id, Appointment* ptr)
        : appointmentID(id), appPtr(ptr), left(NULL), right(NULL) {}
};

class AppointmentBST {
private:
    AppointmentBSTNode* root;

    AppointmentBSTNode* insertNode(AppointmentBSTNode* node, int id, Appointment* ptr) {
        if (node == NULL) {
            return new AppointmentBSTNode(id, ptr);
        }
        if (id < node->appointmentID) {
            node->left = insertNode(node->left, id, ptr);
        } else if (id > node->appointmentID) {
            node->right = insertNode(node->right, id, ptr);
        } else {
            node->appPtr = ptr;
        }
        return node;
    }

    Appointment* searchNode(AppointmentBSTNode* node, int id) const {
        if (node == NULL) {
            return NULL;
        }
        if (id == node->appointmentID) {
            return node->appPtr;
        }
        if (id < node->appointmentID) {
            return searchNode(node->left, id);
        }
        return searchNode(node->right, id);
    }

    AppointmentBSTNode* findMin(AppointmentBSTNode* node) const {
        while (node != NULL && node->left != NULL) {
            node = node->left;
        }
        return node;
    }

    AppointmentBSTNode* deleteNode(AppointmentBSTNode* node, int id) {
        if (node == NULL) {
            return NULL;
        }
        if (id < node->appointmentID) {
            node->left = deleteNode(node->left, id);
        } else if (id > node->appointmentID) {
            node->right = deleteNode(node->right, id);
        } else {
            if (node->left == NULL) {
                AppointmentBSTNode* temp = node->right;
                delete node;
                return temp;
            }
            if (node->right == NULL) {
                AppointmentBSTNode* temp = node->left;
                delete node;
                return temp;
            }
            AppointmentBSTNode* minRight = findMin(node->right);
            node->appointmentID = minRight->appointmentID;
            node->appPtr = minRight->appPtr;
            node->right = deleteNode(node->right, minRight->appointmentID);
        }
        return node;
    }

    void inorderPrint(AppointmentBSTNode* node) const {
        if (node == NULL) {
            return;
        }
        inorderPrint(node->left);
        if (node->appPtr != NULL) {
            cout << "  [BST Key AppID: " << node->appointmentID
                 << "] PatientID: " << node->appPtr->patientID
                 << " | DocID: " << node->appPtr->doctorID
                 << " | Day: " << node->appPtr->day << " | Time: " << node->appPtr->time << "\n";
        }
        inorderPrint(node->right);
    }

    void destroyTree(AppointmentBSTNode* node) {
        if (node == NULL) {
            return;
        }
        destroyTree(node->left);
        destroyTree(node->right);
        delete node;
    }

public:
    AppointmentBST() : root(NULL) {}

    ~AppointmentBST() {
        destroyTree(root);
        root = NULL;
    }

    AppointmentBST(const AppointmentBST&) = delete;
    AppointmentBST& operator=(const AppointmentBST&) = delete;

    void insert(int id, Appointment* ptr) {
        root = insertNode(root, id, ptr);
    }

    Appointment* search(int id) const {
        return searchNode(root, id);
    }

    void remove(int id) {
        root = deleteNode(root, id);
    }

    void displaySortedIndex() const {
        if (root == NULL) {
            cout << "Appointment BST Index is empty.\n";
            return;
        }
        cout << "\n--- Appointment BST Index (Sorted by Appointment ID) ---\n";
        inorderPrint(root);
    }
};

// Manages appointments using a FIFO (First-In, First-Out) Linked Queue
class AppointmentManagement {
private:
    Appointment* front;     // Front of the queue (oldest/next appointment)
    Appointment* rear;      // Rear of the queue (newly added appointment)
    int nextAppointmentID;  // Auto-incrementing appointment ID starting at 101
    AppointmentBST bstIndex;

    // Prints formatted details of a single appointment node
    void printAppointmentRecord(const Appointment* current) const {
        if (current == NULL) {
            return;
        }
        cout << "\nApp ID: " << current->appointmentID;
        cout << "\nPatient ID: " << current->patientID;
        cout << "\nPatient Name: " << current->patientName;
        cout << "\nDisease: " << current->patientDisease;
        cout << "\nDoctor ID: " << current->doctorID;
        cout << "\nSpecialization: " << current->doctorSpecialization;
        cout << "\nDay: " << current->day;
        cout << "\nTime: " << current->time;
        cout << "\nFee: " << current->fee;
        cout << "\n----------------------------\n";
    }

    // Enter for non-empty text input (day / time)
    bool readNonEmptyLine(const string& prompt, string& outValue) const {
        cout << prompt;
        if (!getline(cin, outValue)) {
            return false;
        }
        size_t firstNonSpace = outValue.find_first_not_of(" \t\r\n");
        if (firstNonSpace == string::npos) {
            return false;
        }
        size_t lastNonSpace = outValue.find_last_not_of(" \t\r\n");
        outValue = outValue.substr(firstNonSpace, lastNonSpace - firstNonSpace + 1);
        return true;
    }

public:
    // Initializes an empty appointment queue
    AppointmentManagement()
        : front(NULL), rear(NULL), nextAppointmentID(101) {}

    // Frees all dynamically allocated appointment nodes
    ~AppointmentManagement() {
        while (front != NULL) {
            Appointment* temp = front;
            front = front->next;
            delete temp;
        }
        rear = NULL;
    }

    AppointmentManagement(const AppointmentManagement&) = delete;
    AppointmentManagement& operator=(const AppointmentManagement&) = delete;

    // Books (enqueues) a new appointment after verifying patient and doctor IDs
    void insertAppointment(PatientLinkedList* patientList = NULL, DoctorManagement* doctorList = NULL) {
        int pId, dId;
        string day, time;

        if (doctorList == NULL || doctorList->isEmpty()) {
            cout << "\nNo doctors available! Please add a doctor first.\n";
            return;
        }

        cout << "\nEnter Patient ID: ";
        cin >> pId;
        if (cin.fail()) {
            clearInvalidInput();
            cout << "\nInvalid Patient ID!\n";
            return;
        }

        Patient* pat = (patientList != NULL) ? patientList->searchPatient(pId) : NULL;
        if (pat == NULL) {
            cout << "Patient ID " << pId << " does not exist. Add the patient first.\n";
            return;
        }

        doctorList->displayDoctors();

        cout << "Enter Doctor ID: ";
        cin >> dId;
        if (cin.fail()) {
            clearInvalidInput();
            cout << "\nInvalid Doctor ID!\n";
            return;
        }

        Doctor* doc = doctorList->findDoctor(dId);
        if (doc == NULL) {
            cout << "Doctor ID " << dId << " does not exist. Add the doctor first.\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        if (!readNonEmptyLine("Enter Day: ", day)) {
            cout << "\nDay cannot be empty! Appointment not added.\n";
            return;
        }

        if (!readNonEmptyLine("Enter Time: ", time)) {
            cout << "\nTime cannot be empty! Appointment not added.\n";
            return;
        }

        string pName = pat->name;
        string pDisease = pat->disease;
        string dSpec = doc->specialization;
        double appFee = doc->fee;

        Appointment* newAppointment = new Appointment(
            nextAppointmentID++,
            pId,
            pName,
            pDisease,
            dId,
            dSpec,
            day,
            time,
            appFee
        );

        if (front == NULL) {
            front = rear = newAppointment;
        } else {
            rear->next = newAppointment;
            rear = newAppointment;
        }

        bstIndex.insert(newAppointment->appointmentID, newAppointment);

        cout << "\nAppointment Added Successfully! Auto ID: " << newAppointment->appointmentID << "\n";
    }

    // Searches appointments by Appointment ID or Patient ID
    void searchAppointment() const {
        int choice, id;

        cout << "\nSearch by:\n1. Appointment ID (BST)\n2. Patient ID\nEnter Choice: ";
        cin >> choice;

        if (cin.fail()) {
            clearInvalidInput();
            cout << "\nInvalid search choice!\n";
            return;
        }

        Appointment* current = front;
        bool found = false;

        if (choice == 1) {
            cout << "Enter Appointment ID to Search: ";
            cin >> id;
            if (cin.fail()) {
                clearInvalidInput();
                cout << "\nInvalid ID!\n";
                return;
            }

            Appointment* matched = bstIndex.search(id);
            if (matched != NULL) {
                cout << "\nAppointment Found!\n";
                printAppointmentRecord(matched);
                found = true;
            }
        } else if (choice == 2) {
            cout << "Enter Patient ID to Search: ";
            cin >> id;
            if (cin.fail()) {
                clearInvalidInput();
                cout << "\nInvalid ID!\n";
                return;
            }

            while (current != NULL) {
                if (current->patientID == id) {
                    cout << "\nAppointment Found!\n";
                    printAppointmentRecord(current);
                    found = true;
                }
                current = current->next;
            }
        } else {
            cout << "\nInvalid search choice!\n";
            return;
        }

        if (!found) {
            cout << "\nNo matching appointment found!\n";
        }
    }

    // Updates an existing appointment's linked patient, doctor, day, and time
    void updateAppointment(PatientLinkedList* patientList = NULL, DoctorManagement* doctorList = NULL) {
        int id;

        cout << "\nEnter Appointment ID to Update: ";
        cin >> id;
        if (cin.fail()) {
            clearInvalidInput();
            cout << "\nInvalid ID!\n";
            return;
        }

        Appointment* current = bstIndex.search(id);
        if (current != NULL) {
            int newPId, newDId;
            string newDay, newTime;

            cout << "\nEnter New Patient ID: ";
            cin >> newPId;
            if (cin.fail()) {
                clearInvalidInput();
                cout << "\nInvalid Patient ID!\n";
                return;
            }

            if (doctorList != NULL && !doctorList->isEmpty()) {
                doctorList->displayDoctors();
            }

            cout << "Enter New Doctor ID: \n ";
            cin >> newDId;
            if (cin.fail()) {
                clearInvalidInput();
                cout << "\nInvalid Doctor ID!\n";
                return;
            }

            Patient* pat = (patientList != NULL) ? patientList->searchPatient(newPId) : NULL;
            if (pat == NULL) {
                cout << "Patient ID " << newPId << " does not exist. Appointment not updated.\n";
                return;
            }

            Doctor* doc = (doctorList != NULL) ? doctorList->findDoctor(newDId) : NULL;
            if (doc == NULL) {
                cout << "Doctor ID " << newDId << " does not exist. Appointment not updated.\n";
                return;
            }

            cin.ignore(numeric_limits<streamsize>::max(), '\n');

            if (!readNonEmptyLine("Enter New Day: ", newDay)) {
                cout << "\nDay cannot be empty! Appointment not updated.\n";
                return;
            }

            if (!readNonEmptyLine("Enter New Time: ", newTime)) {
                cout << "\nTime cannot be empty! Appointment not updated.\n";
                return;
            }

            current->patientID = newPId;
            current->patientName = pat->name;
            current->patientDisease = pat->disease;
            current->doctorID = newDId;
            current->doctorSpecialization = doc->specialization;
            current->day = newDay;
            current->time = newTime;
            current->fee = doc->fee;

            cout << "\nAppointment Updated Successfully!\n";
            return;
        }

        cout << "\nAppointment Not Found!\n";
    }

    // Dequeues (removes) the front appointment from the queue (FIFO)
    void deleteAppointment() {
        if (front == NULL) {
            cout << "\nNo Appointments Available!\n";
            return;
        }

        Appointment* temp = front;
        int removedId = temp->appointmentID;
        front = front->next;

        if (front == NULL) {
            rear = NULL;
        }

        bstIndex.remove(removedId);

        delete temp;
        cout << "\nAppointment Removed Successfully!\n";
    }

    // Displays full appointment records in FIFO queue arrival order
    void displayAppointments() const {
        if (front == NULL) {
            cout << "\nNo Appointments Scheduled.\n";
            return;
        }
        cout << "\n--- Scheduled Appointments (FIFO Order) ---\n";
        const Appointment* current = front;
        while (current != NULL) {
            printAppointmentRecord(current);
            current = current->next;
        }
    }

    // BST index summary helper for AppointmentManagement
    void displayAppointmentBSTIndex() const {
        bstIndex.displaySortedIndex();
    }
};

// Interactive menu for Appointment Management operations
void appointmentModuleMenu(AppointmentManagement& appointmentSystem, PatientLinkedList& patients, DoctorManagement& doctors) {
    int appointmentChoice;

    do {
        cout << "\n===== APPOINTMENT MANAGEMENT =====";
        cout << "\n1. Insert Appointment";
        cout << "\n2. Search Appointment";
        cout << "\n3. Update Appointment";
        cout << "\n4. Delete Appointment";
        cout << "\n5. Display All Appointments";
        cout << "\n6. Display Appointment BST Index";
        cout << "\n0. Back / Exit";

        cout << "\nEnter Choice: ";
        cin >> appointmentChoice;

        if (cin.fail()) {
            clearInvalidInput();
            cout << "\nInvalid choice! Please try again.\n";
            continue;
        }

        switch (appointmentChoice) {
            case 1:
                appointmentSystem.insertAppointment(&patients, &doctors);
                break;

            case 2:
                appointmentSystem.searchAppointment();
                break;

            case 3:
                appointmentSystem.updateAppointment(&patients, &doctors);
                break;

            case 4:
                appointmentSystem.deleteAppointment();
                break;

            case 5:
                appointmentSystem.displayAppointments();
                break;

            case 6:
                appointmentSystem.displayAppointmentBSTIndex();
                break;

            case 0:
                cout << "\nExiting Appointment Management...\n";
                break;

            default:
                cout << "\nInvalid choice! Please try again.\n";
                break;
        }

    } while (appointmentChoice != 0);
}

// =========================================================
// COMBINED HOSPITAL MANAGEMENT SYSTEM ENTRY POINT
// =========================================================

int main() {
    // Initialize the three core data structures
    DoctorManagement doctorSystem;
    PatientLinkedList patientSystem;
    AppointmentManagement appointmentSystem;

    int mainChoice;

    do {
        cout << "\n==================================================";
        cout << "\n      HOSPITAL MANAGEMENT SYSTEM ";
        cout << "\n==================================================";
        cout << "\n1. Doctor Management Module";
        cout << "\n2. Appointment Management Module";
        cout << "\n3. Patient Management Module";
        cout << "\n0. Exit System";
        cout << "\nEnter Choice:";
        cin >> mainChoice;

        if (cin.fail()) {
            clearInvalidInput();
            cout << "\n Invalid input! Please enter a number. \n";
            continue;
        }
        switch (mainChoice) {
            case 1:
                doctorModuleMenu(doctorSystem);
                break;
            case 2:
                appointmentModuleMenu(appointmentSystem, patientSystem, doctorSystem);
                break;
            case 3:
                PatientModuleMenu(patientSystem);
                break;
            case 0:
                cout << "\n Exiting Hospital Management System...\n";
                break;
            default:
                cout << "\n Invalid choice! Try again.\n";
                break;
        }
    } while (mainChoice != 0);

    return 0;
}
