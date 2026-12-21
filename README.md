#include <iostream>
#include <string>
#include <vector>
using namespace std;

// الكلاس الأب
class Robot {
private:
    int id;
protected:
    string name;
    int battery = 100;

    bool consume(int amount) {
        if (battery < amount) {
            cout << "Not enough battery.\n";
            return false;
        }
        battery -= amount;
        return true;
    }
public:
    Robot(int id, string name) : id(id), name(name) {}
    ~Robot() { cout << name << " destroyed\n"; }

    void charge() { battery = 100; }           // شحن كامل
    void charge(int amount) {                  // شحن بمقدار محدد
        if (amount > 0) battery += amount;
        if (battery > 100) battery = 100;
    }
    void displayInfo() const {
        cout << id << ") " << name << " | Battery: " << battery << "%";
    }
};

class CleaningRobot : public Robot {
private:
    int totalArea = 0;
public:
    CleaningRobot(int id, string name) : Robot(id, name) {}

    void clean(int area) { clean(area, false); }
    void clean(int area, bool deep) {
        if (area > 0 && consume(deep ? area * 2 : area)) totalArea += area;
    }
    void displayInfo() const {
        Robot::displayInfo();
        cout << " | Cleaned: " << totalArea << " m2\n";
    }
};

class DeliveryRobot : public Robot {
private:
    string cargo;
    double maxLoad;
    int deliveries = 0;
public:
    DeliveryRobot(int id, string name, double maxLoad)
        : Robot(id, name), maxLoad(maxLoad) {}

    void loadPackage(string item) { loadPackage(item, 1.0); }
    void loadPackage(string item, double weight) {
        if (!cargo.empty())        cout << "Already carrying a package.\n";
        else if (weight > maxLoad) cout << "Too heavy!\n";
        else                       cargo = item;
    }
    void deliver() {
        if (cargo.empty()) cout << "Nothing to deliver.\n";
        else if (consume(15)) {
            cargo = "";
            deliveries++;
        }
    }
    void displayInfo() const {
        Robot::displayInfo();
        cout << " | Deliveries: " << deliveries
             << " | Cargo: " << (cargo.empty() ? "none" : cargo) << "\n";
    }
};

// يطلب رقم الروبوت ويرجعه، أو nullptr إذا كان الرقم خطأ
template <class T>
T* pick(const vector<T*>& list) {
    int i = 0;
    cout << "Robot number (1-" << list.size() << "): ";
    cin >> i;
    if (i >= 1 && i <= (int)list.size()) return list[i - 1];
    cout << "Invalid number.\n";
    return nullptr;
}

int main() {
    vector<CleaningRobot*> cleaners;
    vector<DeliveryRobot*> couriers;
    int choice, nextId = 1;

    while (true) {
        cout << "\n1.Add cleaner  2.Add courier  3.Show all  4.Clean\n"
             << "5.Load  6.Deliver  7.Charge  0.Exit\nChoice: ";
        if (!(cin >> choice) || choice == 0) break;

        string text;
        double number = 0;

        if (choice == 1) {
            cout << "Name: "; cin >> text;
            cleaners.push_back(new CleaningRobot(nextId++, text));
        }
        else if (choice == 2) {
            cout << "Name and max load: "; cin >> text >> number;
            couriers.push_back(new DeliveryRobot(nextId++, text, number));
        }
        else if (choice == 3) {
            for (auto r : cleaners) r->displayInfo();
            for (auto r : couriers) r->displayInfo();
        }
        else if (choice == 4) {
            if (auto r = pick(cleaners)) {
                int area; char deep;
                cout << "Area and deep clean (y/n): "; cin >> area >> deep;
                r->clean(area, deep == 'y');
            }
        }
        else if (choice == 5) {
            if (auto r = pick(couriers)) {
                cout << "Item and weight (0 = default): "; cin >> text >> number;
                if (number > 0) r->loadPackage(text, number);
                else            r->loadPackage(text);
            }
        }
        else if (choice == 6) {
            if (auto r = pick(couriers)) r->deliver();
        }
        else if (choice == 7) {
            cout << "1) Cleaner  2) Courier: "; cin >> choice;
            Robot* r = nullptr;
            if (choice == 1)      r = pick(cleaners);
            else if (choice == 2) r = pick(couriers);
            if (r) {
                cout << "Amount (0 = full): "; cin >> number;
                if (number > 0) r->charge((int)number);
                else            r->charge();
            }
            choice = 7;   // حتى لا يخرج البرنامج بالخطأ
        }
    }

    for (auto r : cleaners) delete r;
    for (auto r : couriers) delete r;
}
