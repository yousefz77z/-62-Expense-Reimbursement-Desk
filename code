#include <iostream>
#include <string>
using namespace std;

const int MAX = 100;
int top = -1;
int requests[MAX];
int front = 0;
int rear = -1;
int nextID = 1001;

struct Claim {
    int id;
    string name;
    string description;
    double amount;
    string status;
    Claim *next;
};

struct TreeNode {
    int id;
    TreeNode *left;
    TreeNode *right;
};

struct UndoAction {
    int id;
    string oldStatus;
    string newStatus;
};

Claim *head = nullptr;
TreeNode *root = nullptr;
UndoAction actions[MAX];

bool readInt(int &value) {
    if (cin >> value) {
        return true;
    }

    cin.clear();
    cin.ignore(10000, '\n');
    cout << "\nInvalid input. Please enter a number.\n";
    return false;
}

bool readDouble(double &value) {
    if (cin >> value) {
        return true;
    }

    cin.clear();
    cin.ignore(10000, '\n');
    cout << "\nInvalid input. Please enter a valid amount.\n";
    return false;
}

void addClaim(int id, string name, double amount, string description) {
    Claim *newClaim = new Claim;

    newClaim->id = id;
    newClaim->name = name;
    newClaim->amount = amount;
    newClaim->description = description;
    newClaim->status = "New";
    newClaim->next = nullptr;

    if (head == nullptr) {
        head = newClaim;
    } else {
        Claim *temp = head;

        while (temp->next != nullptr) {
            temp = temp->next;
        }

        temp->next = newClaim;
    }
}

Claim *findClaim(int id) {
    Claim *temp = head;

    while (temp != nullptr) {
        if (temp->id == id) {
            return temp;
        }

        temp = temp->next;
    }

    return nullptr;
}

void Displayclaims() {
    if (head == nullptr) {
        cout << "\nNo claims found.\n";
        return;
    }

    Claim *temp = head;

    while (temp != nullptr) {
        cout << "\n-------------------------\n";
        cout << "ID: " << temp->id << endl;
        cout << "Name: " << temp->name << endl;
        cout << "Amount: " << temp->amount << endl;
        cout << "Description: " << temp->description << endl;
        cout << "Status: " << temp->status << endl;

        temp = temp->next;
    }

    cout << "-------------------------\n";
}

void Displayclaimsbystatus(string status) {
    Claim *temp = head;
    bool found = false;

    while (temp != nullptr) {
        if (temp->status == status) {
            cout << "\n-------------------------\n";
            cout << "ID: " << temp->id << endl;
            cout << "Name: " << temp->name << endl;
            cout << "Amount: " << temp->amount << endl;
            cout << "Description: " << temp->description << endl;
            cout << "Status: " << temp->status << endl;

            found = true;
        }

        temp = temp->next;
    }

    if (!found) {
        cout << "\nNo " << status << " claims found.\n";
    } else {
        cout << "-------------------------\n";
    }
}

void DeleteclaimFromList(int id) {
    Claim *temp = head;
    Claim *previous = nullptr;

    while (temp != nullptr && temp->id != id) {
        previous = temp;
        temp = temp->next;
    }

    if (temp == nullptr) {
        return;
    }

    if (previous == nullptr) {
        head = temp->next;
    } else {
        previous->next = temp->next;
    }

    delete temp;
}

TreeNode *insertClaim(TreeNode *node, int id) {
    if (node == nullptr) {
        TreeNode *newNode = new TreeNode;
        newNode->id = id;
        newNode->left = nullptr;
        newNode->right = nullptr;
        return newNode;
    }

    if (id < node->id) {
        node->left = insertClaim(node->left, id);
    } else if (id > node->id) {
        node->right = insertClaim(node->right, id);
    }

    return node;
}

bool searchBST(TreeNode *node, int id) {
    if (node == nullptr) {
        return false;
    }

    if (node->id == id) {
        return true;
    }

    if (id < node->id) {
        return searchBST(node->left, id);
    }

    return searchBST(node->right, id);
}

TreeNode *findMin(TreeNode *node) {
    while (node->left != nullptr) {
        node = node->left;
    }

    return node;
}

TreeNode *deleteBST(TreeNode *node, int id) {
    if (node == nullptr) {
        return nullptr;
    }

    if (id < node->id) {
        node->left = deleteBST(node->left, id);
    } else if (id > node->id) {
        node->right = deleteBST(node->right, id);
    } else {
        if (node->left == nullptr) {
            TreeNode *temp = node->right;
            delete node;
            return temp;
        } else if (node->right == nullptr) {
            TreeNode *temp = node->left;
            delete node;
            return temp;
        }

        TreeNode *temp = findMin(node->right);
        node->id = temp->id;
        node->right = deleteBST(node->right, temp->id);
    }

    return node;
}

void inorder(TreeNode *node) {
    if (node == nullptr) {
        return;
    }

    inorder(node->left);
    cout << node->id << " ";
    inorder(node->right);
}

void preorder(TreeNode *node) {
    if (node == nullptr) {
        return;
    }

    cout << node->id << " ";
    preorder(node->left);
    preorder(node->right);
}

bool isQueueEmpty() { return front > rear; }

int queueSize() {
    if (isQueueEmpty()) {
        return 0;
    }

    return rear - front + 1;
}

int getFront() {
    if (isQueueEmpty()) {
        return -1;
    }

    return requests[front];
}

bool enqueue(int id) {
    if (queueSize() == MAX) {
        cout << "\nQueue is full.\n";
        return false;
    }

    if (rear == MAX - 1) {
        int j = 0;

        for (int i = front; i <= rear; i++) {
            requests[j] = requests[i];
            j++;
        }

        front = 0;
        rear = j - 1;
    }

    requests[++rear] = id;

    return true;
}

int dequeue() {
    if (isQueueEmpty()) {
        return -1;
    }

    int id = requests[front];
    front++;

    if (front > rear) {
        front = 0;
        rear = -1;
    }

    return id;
}

void removeFromQueue(int id) {
    for (int i = front; i <= rear; i++) {
        if (requests[i] == id) {
            for (int j = i; j < rear; j++) {
                requests[j] = requests[j + 1];
            }

            rear--;
            break;
        }
    }

    if (isQueueEmpty()) {
        front = 0;
        rear = -1;
    }
}

bool isStackEmpty() { return top == -1; }

int stackSize() { return top + 1; }

bool peek(UndoAction &action) {
    if (isStackEmpty()) {
        return false;
    }

    action = actions[top];
    return true;
}

bool pop(UndoAction &action) {
    if (isStackEmpty()) {
        return false;
    }

    action = actions[top];
    top--;

    return true;
}

bool push(int id, string oldStatus, string newStatus) {
    if (stackSize() == MAX) {
        cout << "\nUndo Stack is full.\n";
        return false;
    }

    top++;

    actions[top].id = id;
    actions[top].oldStatus = oldStatus;
    actions[top].newStatus = newStatus;

    return true;
}

void removeFromStack(int id) {
    int i = 0;

    while (i <= top) {
        if (actions[i].id == id) {
            for (int j = i; j < top; j++) {
                actions[j] = actions[j + 1];
            }

            top--;
        } else {
            i++;
        }
    }
}

void Undolastdecision() {
    UndoAction action;

    if (!peek(action)) {
        cout << "\nNothing to undo.\n";
        return;
    }

    Claim *claim = findClaim(action.id);

    if (claim == nullptr) {
        pop(action);
        cout << "\nClaim not found. Undo cancelled.\n";
        return;
    }

    if (action.oldStatus == "Pending") {
        if (!enqueue(action.id)) {
            cout << "\nCannot undo. Review queue is full.\n";
            return;
        }
    }

    pop(action);
    claim->status = action.oldStatus;

    cout << "\nLast decision has been undone.\n";

    if (action.oldStatus == "Pending") {
        cout << "Claim returned to review queue.\n";
    }
}

void Addnewclaim() {
    string name, description;
    double amount;

    cin.ignore(10000, '\n');

    cout << "\nEnter Claim Name: ";
    getline(cin, name);

    cout << "Enter Amount: ";

    if (!readDouble(amount)) {
        return;
    }

    if (amount <= 0) {
        cout << "\nAmount must be greater than zero.\n";
        return;
    }

    cin.ignore(10000, '\n');

    cout << "Enter Description: ";
    getline(cin, description);

    int id = nextID++;

    addClaim(id, name, amount, description);
    root = insertClaim(root, id);

    cout << "\nClaim added successfully.\n";
    cout << "Claim ID: " << id << endl;
}

void Searchclaim() {
    int id;

    cout << "\nEnter Claim ID: ";

    if (!readInt(id)) {
        return;
    }

    if (searchBST(root, id)) {
        Claim *claim = findClaim(id);

        if (claim != nullptr) {
            cout << "\nClaim Found\n";
            cout << "Name: " << claim->name << endl;
            cout << "Amount: " << claim->amount << endl;
            cout << "Description: " << claim->description << endl;
            cout << "Status: " << claim->status << endl;
        }
    } else {
        cout << "\nClaim not found.\n";
    }
}

void Updateclaim() {
    int id;

    cout << "\nEnter Claim ID: ";

    if (!readInt(id)) {
        return;
    }

    Claim *claim = findClaim(id);

    if (claim == nullptr) {
        cout << "\nClaim not found.\n";
        return;
    }

    string newName, newDescription;
    double newAmount;

    cin.ignore(10000, '\n');

    cout << "Enter New Name: ";
    getline(cin, newName);

    cout << "Enter New Amount: ";

    if (!readDouble(newAmount)) {
        return;
    }

    if (newAmount <= 0) {
        cout << "\nAmount must be greater than zero.\n";
        return;
    }

    cin.ignore(10000, '\n');

    cout << "Enter New Description: ";
    getline(cin, newDescription);

    claim->name = newName;
    claim->amount = newAmount;
    claim->description = newDescription;

    cout << "\nClaim updated successfully.\n";
}

void Deleteclaim() {
    int id;

    cout << "\nEnter Claim ID: ";

    if (!readInt(id)) {
        return;
    }

    if (!searchBST(root, id)) {
        cout << "\nClaim not found.\n";
        return;
    }

    removeFromQueue(id);
    removeFromStack(id);

    DeleteclaimFromList(id);
    root = deleteBST(root, id);

    cout << "\nClaim deleted successfully.\n";
}

void Addtoreviewqueue() {
    int id;

    cout << "\nEnter Claim ID: ";

    if (!readInt(id)) {
        return;
    }

    Claim *claim = findClaim(id);

    if (claim == nullptr) {
        cout << "\nClaim not found.\n";
        return;
    }

    if (claim->status != "New") {
        cout << "\nThis claim cannot be added to the queue.\n";
        return;
    }

    if (enqueue(id)) {
        claim->status = "Pending";
        cout << "\nClaim added to review queue.\n";
    }
}

void Processnextclaim() {
    if (isQueueEmpty()) {
        cout << "\nReview queue is empty.\n";
        return;
    }

    if (stackSize() == MAX) {
        cout << "\nUndo Stack is full. Cannot process claim.\n";
        return;
    }

    int id = dequeue();
    Claim *claim = findClaim(id);

    if (claim == nullptr) {
        cout << "\nClaim not found.\n";
        return;
    }

    claim->status = "Under Review";

    cout << "\nClaim ID: " << claim->id << endl;
    cout << "Name: " << claim->name << endl;
    cout << "Amount: " << claim->amount << endl;

    int choice;

    cout << "\n1. Approve Claim\n";
    cout << "2. Reject Claim\n";
    cout << "Enter your choice: ";

    if (!readInt(choice)) {
        if (enqueue(id)) {
            claim->status = "Pending";
        } else {
            claim->status = "New";
            cout << "\nClaim could not return to the queue. Status changed to "
                    "New.\n";
        }

        return;
    }

    if (choice == 1) {
        if (push(id, "Pending", "Approved")) {
            claim->status = "Approved";
            cout << "\nClaim Approved.\n";
        } else {
            if (enqueue(id)) {
                claim->status = "Pending";
            } else {
                claim->status = "New";
                cout << "\nClaim could not return to the queue. Status changed "
                        "to New.\n";
            }
        }

    } else if (choice == 2) {
        if (push(id, "Pending", "Rejected")) {
            claim->status = "Rejected";
            cout << "\nClaim Rejected.\n";
        } else {
            if (enqueue(id)) {
                claim->status = "Pending";
            } else {
                claim->status = "New";
                cout << "\nClaim could not return to the queue. Status changed "
                        "to New.\n";
            }
        }

    } else {
        if (enqueue(id)) {
            claim->status = "Pending";
            cout << "\nInvalid choice. Claim returned to review queue.\n";
        } else {
            claim->status = "New";
            cout << "\nInvalid choice. Claim could not return to the queue. "
                    "Status changed to New.\n";
        }
    }
}

void clearClaims() {
    Claim *temp;

    while (head != nullptr) {
        temp = head;
        head = head->next;
        delete temp;
    }
}

void clearBST(TreeNode *node) {
    if (node == nullptr) {
        return;
    }

    clearBST(node->left);
    clearBST(node->right);

    delete node;
}

void Sortclaimsbyamount() {
    if (head == nullptr || head->next == nullptr) {
        cout << "\nNot enough claims to sort.\n";
        return;
    }

    bool swapped;

    do {
        swapped = false;

        Claim *previous = nullptr;
        Claim *current = head;

        while (current->next != nullptr) {
            Claim *next = current->next;

            if (current->amount > next->amount) {
                current->next = next->next;
                next->next = current;

                if (previous == nullptr) {
                    head = next;
                } else {
                    previous->next = next;
                }

                previous = next;
                swapped = true;
            } else {
                previous = current;
                current = current->next;
            }
        }

    } while (swapped);

    cout << "\nClaims sorted by amount successfully.\n";
    Displayclaims();
}

void showMenu() {
    cout << "\n========================================\n";
    cout << "       EXPENSE REIMBURSEMENT DESK\n";
    cout << "========================================\n";
    cout << "1. Add New Claim\n";
    cout << "2. Display All Claims\n";
    cout << "3. Search Claim By ID\n";
    cout << "4. Update Claim\n";
    cout << "5. Delete Claim\n";
    cout << "6. Add Claim To Review Queue\n";
    cout << "7. Process Next Claim\n";
    cout << "8. Undo Last Decision\n";
    cout << "9. Display BST (Inorder & Preorder)\n";
    cout << "10. Display Approved Claims\n";
    cout << "11. Display Rejected Claims\n";
    cout << "12. Sort Claims By Amount\n";
    cout << "13. Exit\n";
    cout << "========================================\n";
    cout << "Enter your choice: ";
}

int main() {
    int choice = 0;

    do {
        showMenu();

        if (!readInt(choice)) {
            continue;
        }

        switch (choice) {
        case 1:
            Addnewclaim();
            break;

        case 2:
            Displayclaims();
            break;

        case 3:
            Searchclaim();
            break;

        case 4:
            Updateclaim();
            break;

        case 5:
            Deleteclaim();
            break;

        case 6:
            Addtoreviewqueue();
            break;

        case 7:
            Processnextclaim();
            break;

        case 8:
            Undolastdecision();
            break;

        case 9:
            if (root == nullptr) {
                cout << "\nBST is empty.\n";
            } else {
                cout << "\nBST Inorder: ";
                inorder(root);

                cout << "\nBST Preorder: ";
                preorder(root);

                cout << endl;
            }
            break;

        case 10:
            Displayclaimsbystatus("Approved");
            break;

        case 11:
            Displayclaimsbystatus("Rejected");
            break;

        case 12:
            Sortclaimsbyamount();
            break;

        case 13:
            cout << "\nExiting Program...\n";
            break;

        default:
            cout << "\nInvalid choice. Try again.\n";
        }

    } while (choice != 13);

    clearClaims();
    clearBST(root);

    head = nullptr;
    root = nullptr;

    return 0;
}
