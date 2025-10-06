#include <iostream>
#include <vector>
#include <string>
#include <unordered_map>
#include <fstream>
#include <iomanip>
#include <algorithm>
using namespace std;

// Structure to represent a stock item
struct StockItem {
    int id;
    string name;
    int quantity;
    double price;

    // Function to write StockItem to a binary file
    void write(ofstream& ofs) const {
        ofs.write((char*)&id, sizeof(id));
        size_t name_len = name.size();
        ofs.write((char*)&name_len, sizeof(name_len));
        ofs.write(name.c_str(), name_len);
        ofs.write((char*)&quantity, sizeof(quantity));
        ofs.write((char*)&price, sizeof(price));
    }

    // Function to read StockItem from a binary file
    void read(ifstream& ifs) {
        ifs.read((char*)&id, sizeof(id));
        size_t name_len;
        ifs.read((char*)&name_len, sizeof(name_len));
        name.resize(name_len);
        ifs.read(&name[0], name_len);
        ifs.read((char*)&quantity, sizeof(quantity));
        ifs.read((char*)&price, sizeof(price));
    }
};

// Structure to represent a user account
struct Account {
    string username;
    string password;

    // Function to write Account to a binary file
    void write(ofstream& ofs) const {
        size_t username_len = username.size();
        ofs.write((char*)&username_len, sizeof(username_len));
        ofs.write(username.c_str(), username_len);
        size_t password_len = password.size();
        ofs.write((char*)&password_len, sizeof(password_len));
        ofs.write(password.c_str(), password_len);
    }

    // Function to read Account from a binary file
    void read(ifstream& ifs) {
        size_t username_len;
        ifs.read((char*)&username_len, sizeof(username_len));
        username.resize(username_len);
        ifs.read(&username[0], username_len);
        size_t password_len;
        ifs.read((char*)&password_len, sizeof(password_len));
        password.resize(password_len);
        ifs.read(&password[0], password_len);
    }
};

// Function to display the main menu
void displayMainMenu() {
    cout << "===Welcome to Stock Manager!=== \nHere you will be able to keep a detailed report about your product. \nTo get started, please log in.(if you are not already in the sistem, please create an account)." << endl;
    cout << "\n==============================================" << endl;
    cout << "1. Login as Manager" << endl;
    cout << "2. Create New Account" << endl;
    cout << "3. Change Password" << endl;
    cout << "4. Exit" << endl;
    cout << "==============================================" << endl;
    cout << "\nChoose an option: ";
}

// Function to display the department menu
void displayDepartmentMenu() {
    cout << "======================================" << endl;
    cout << "=== Department Menu ===" << endl;
    cout << "======================================" << endl;
    cout << "Please, choose a department in which you want make amendments." << endl;
    cout << "\nChoose a department:" << endl;
    cout << "1. Electronics" << endl;
    cout << "2. Clothing" << endl;
    cout << "3. Groceries" << endl;
    cout << "4. Exit" << endl;
    cout << "\nChoose an option: ";
}

// Function to display the stock manager menu
void displayStockMenu() {
    cout << "\n======================================" << endl;
    cout << "Stock Manager" << endl;
    cout << "1. Add Item" << endl;
    cout << "2. View Items" << endl;
    cout << "3. Update Item" << endl;
    cout << "4. Delete Item" << endl;
    cout << "5. Filter Items" << endl;
    cout << "6. Calculate Summary" << endl;
    cout << "7. Sort Items" << endl;
    cout << "8. Save and Logout" << endl;
    cout << "======================================" << endl;
    cout << "\nChoose an option: ";
}

// Function to validate integer input
int getIntInput() {
    int input;
    while (true) {
        cin >> input;
        if (cin.fail()) {
            cin.clear(); // Clear the error flag
            cin.ignore(numeric_limits<streamsize>::max(), '\n'); // Ignore the invalid input
            cout << "\nInvalid input. Please enter a number: ";
        }
        else {
            cin.ignore(numeric_limits<streamsize>::max(), '\n'); // Clear the buffer
            return input;
        }
    }
}

// Function to validate double input
double getDoubleInput() {
    double input;
    while (true) {
        cin >> input;
        if (cin.fail()) {
            cin.clear(); // Clear the error flag
            cin.ignore(numeric_limits<streamsize>::max(), '\n'); // Ignore the invalid input
            cout << "\nInvalid input. Please enter a number: ";
        }
        else {
            cin.ignore(numeric_limits<streamsize>::max(), '\n'); // Clear the buffer
            return input;
        }
    }
}

// Function to add a new stock item
void addItem(vector<StockItem>& stock) {
    StockItem newItem;
    cout << "\nEnter ID (enter 6 numbers): ";
    newItem.id = getIntInput();
    cout << "Enter name: ";
    getline(cin, newItem.name);
    cout << "Enter quantity: ";
    newItem.quantity = getIntInput();
    cout << "Enter price: ";
    newItem.price = getDoubleInput();
    stock.push_back(newItem);
    cout << "Item added successfully!" << endl;
}

// Function to view all stock items
void viewItems(const vector<StockItem>& stock) {
    if (stock.empty()) {
        cout << "\nNo items in stock." << endl;
    }
    else {
        cout << setw(10) << "ID" << setw(20) << "Name" << setw(10) << "Quantity" << setw(10) << "Price ($)" << endl;
        for (const auto& item : stock) {
            cout << setw(10) << item.id << setw(20) << item.name
                << setw(10) << item.quantity << setw(10) << item.price << endl;
        }
    }
}

// Function to update a stock item
void updateItem(vector<StockItem>& stock) {
    int id;
    cout << "\nEnter the ID of the item to update: ";
    id = getIntInput();
    bool found = false;
    for (auto& item : stock) {
        if (item.id == id) {
            found = true;
            cout << "\nEnter new name: ";
            getline(cin, item.name);
            cout << "Enter new quantity: ";
            item.quantity = getIntInput();
            cout << "Enter new price: ";
            item.price = getDoubleInput();
            cout << "Item updated successfully!\n" << endl;
            break;
        }
    }
    if (!found) {
        cout << "\nItem with ID " << id << " not found." << endl;
    }
}

// Function to delete a stock item
void deleteItem(vector<StockItem>& stock) {
    int id;
    cout << "Enter the ID of the item to delete: ";
    id = getIntInput();
    auto it = stock.begin();
    bool found = false;
    for (; it != stock.end(); ++it) {
        if (it->id == id) {
            found = true;
            stock.erase(it);
            cout << "Item deleted successfully!\n" << endl;
            break;
        }
    }
    if (!found) {
        cout << "Item with ID " << id << " not found." << endl;
    }
}

// Function to filter stock items
void filterItems(const vector<StockItem>& stock) {
    int choice;
    cout << "Filter by: " << endl;
    cout << "1. Quantity" << endl;
    cout << "2. Price" << endl;
    cout << "3. Name" << endl;
    cout << "Choose an option: ";
    choice = getIntInput();

    switch (choice) {
    case 1: {
        int quantity;
        cout << "Enter minimum quantity: ";
        quantity = getIntInput();
        for (const auto& item : stock) {
            if (item.quantity >= quantity) {
                cout << setw(10) << item.id << setw(20) << item.name
                    << setw(10) << item.quantity << setw(10) << item.price << endl;
            }
        }
        break;
    }
    case 2: {
        double price;
        cout << "Enter maximum price: ";
        price = getDoubleInput();
        for (const auto& item : stock) {
            if (item.price <= price) {
                cout << setw(10) << item.id << setw(20) << item.name
                    << setw(10) << item.quantity << setw(10) << item.price << endl;
            }
        }
        break;
    }
    case 3: {
        string name;
        cout << "Enter name to search: ";
        getline(cin, name);
        for (const auto& item : stock) {
            if (item.name.find(name) != string::npos) {
                cout << setw(10) << item.id << setw(20) << item.name
                    << setw(10) << item.quantity << setw(10) << item.price << endl;
            }
        }
        break;
    }
    default:
        cout << "Invalid choice.\n" << endl;
    }
}

// Function to calculate summary characteristics
void calculateSummary(const vector<StockItem>& stock) {
    int totalQuantity = 0;
    double totalValue = 0.0;

    for (const auto& item : stock) {
        totalQuantity += item.quantity;
        totalValue += item.quantity * item.price;
    }

    cout << "Total Quantity: " << totalQuantity << endl;
    cout << "Total Value: " << totalValue << endl;
}

// Function to sort stock items
void sortItems(vector<StockItem>& stock) {
    int choice;
    cout << "Sort by: " << endl;
    cout << "1. ID" << endl;
    cout << "2. Name" << endl;
    cout << "3. Price" << endl;
    cout << "Choose an option: ";
    choice = getIntInput();

    switch (choice) {
    case 1:
        sort(stock.begin(), stock.end(), [](const StockItem& a, const StockItem& b) {
            return a.id < b.id;
            });
        break;
    case 2:
        sort(stock.begin(), stock.end(), [](const StockItem& a, const StockItem& b) {
            return a.name < b.name;
            });
        break;
    case 3:
        sort(stock.begin(), stock.end(), [](const StockItem& a, const StockItem& b) {
            return a.price < b.price;
            });
        break;
    default:
        cout << "Invalid choice." << endl;
    }
}

// Function to create a new account
void createAccount(vector<Account>& accounts) {
    Account newAccount;
    cout << "\nEnter your future username, write firts small letter of your name after '.' and your surname: ";
    cin >> newAccount.username;
    cout << "Enter password: ";
    cin >> newAccount.password;
    accounts.push_back(newAccount);
    cout << "Account created successfully!\n" << endl;
}

// Function to change password
void changePassword(vector<Account>& accounts) {
    string username;
    cout << "\nEnter username: ";
    cin >> username;
    bool found = false;
    for (auto& account : accounts) {
        if (account.username == username) {
            found = true;
            cout << "Enter new password: ";
            cin >> account.password;
            cout << "Password changed successfully!\n" << endl;
            break;
        }
    }
    if (!found) {
        cout << "Account with username " << username << " not found.\n" << endl;
    }
}

// Function to login as manager
bool login(const vector<Account>& accounts) {
    string username, password;
    cout << "\nEnter username: ";
    cin >> username;
    cout << "Enter password: ";
    cin >> password;
    for (const auto& account : accounts) {
        if (account.username == username && account.password == password) {
            cout << "Login successful!\n" << endl;
            return true;
        }
    }
    cout << "Invalid username or password.\n" << endl;
    return false;
}

// Function to save stock items to a binary file
void saveStock(const vector<StockItem>& stock, const string& filename) {
    ofstream ofs(filename, ios::binary);
    size_t size = stock.size();
    ofs.write((char*)&size, sizeof(size));
    for (const auto& item : stock) {
        item.write(ofs);
    }
    ofs.close();
}

// Function to load stock items from a binary file
void loadStock(vector<StockItem>& stock, const string& filename) {
    ifstream ifs(filename, ios::binary);
    if (!ifs) return;
    size_t size;
    ifs.read((char*)&size, sizeof(size));
    stock.resize(size);
    for (auto& item : stock) {
        item.read(ifs);
    }
    ifs.close();
}

// Function to save accounts to a binary file
void saveAccounts(const vector<Account>& accounts, const string& filename) {
    ofstream ofs(filename, ios::binary);
    size_t size = accounts.size();
    ofs.write((char*)&size, sizeof(size));
    for (const auto& account : accounts) {
        account.write(ofs);
    }
    ofs.close();
}

// Function to load accounts from a binary file
void loadAccounts(vector<Account>& accounts, const string& filename) {
    ifstream ifs(filename, ios::binary);
    if (!ifs) return;
    size_t size;
    ifs.read((char*)&size, sizeof(size));
    accounts.resize(size);
    for (auto& account : accounts) {
        account.read(ifs);
    }
    ifs.close();
}

int main() {
    vector<StockItem> electronics, clothing, groceries;
    unordered_map<int, vector<StockItem>*> departments = {
        {1, &electronics},
        {2, &clothing},
        {3, &groceries}
    };
    vector<Account> accounts;
    loadAccounts(accounts, "accounts.bin");
    loadStock(electronics, "electronics.bin");
    loadStock(clothing, "clothing.bin");
    loadStock(groceries, "groceries.bin");

    int choice;

    do {
        displayMainMenu();
        choice = getIntInput();

        switch (choice) {
        case 1:
            if (login(accounts)) {
                int departmentChoice;
                do {
                    displayDepartmentMenu();
                    departmentChoice = getIntInput();

                    if (departmentChoice == 4) {
                        cout << "Logging out..." << endl;
                        break;
                    }
                    else if (departments.find(departmentChoice) != departments.end()) {
                        vector<StockItem>* currentStock = departments[departmentChoice];
                        int stockChoice;
                        do {
                            displayStockMenu();
                            stockChoice = getIntInput();

                            switch (stockChoice) {
                            case 1:
                                addItem(*currentStock);
                                break;
                            case 2:
                                viewItems(*currentStock);
                                break;
                            case 3:
                                updateItem(*currentStock);
                                break;
                            case 4:
                                deleteItem(*currentStock);
                                break;
                            case 5:
                                filterItems(*currentStock);
                                break;
                            case 6:
                                calculateSummary(*currentStock);
                                break;
                            case 7:
                                sortItems(*currentStock);
                                break;
                            case 8:
                                cout << "\nLogging out from department..." << endl;
                                break;
                            default:
                                cout << "Invalid choice. Please try again." << endl;
                            }
                        } while (stockChoice != 8);
                        saveStock(*currentStock, departmentChoice == 1 ? "electronics.bin" : departmentChoice == 2 ? "clothing.bin" : "groceries.bin");
                    }
                    else {
                        cout << "Invalid department. Please try again." << endl;
                    }
                } while (departmentChoice != 4);
            }
            break;
        case 2:
            createAccount(accounts);
            saveAccounts(accounts, "accounts.bin");
            break;
        case 3:
            changePassword(accounts);
            saveAccounts(accounts, "accounts.bin");
            break;
        case 4:
            cout << "Exiting..." << endl;
            cout << "Session is over. Have a nice day and do not forget to stay hydrated!=)" << endl;
            cout << "===================================================================================" << endl;
            break;
        default:
            cout << "Invalid choice. Please try again." << endl;
        }
    } while (choice != 4);

    return 0;
}
