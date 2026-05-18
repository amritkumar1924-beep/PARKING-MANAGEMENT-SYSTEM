# PARKING-MANAGEMENT-SYSTEM
#include <iostream> 

#include <string> 

using namespace std; 

class ParkingLot { 

private: 

    string vehicleNumber[50]; 

    string vehicleType[50]; 

    int totalSlots; 

    int count; 

public: 

    ParkingLot(int slots) { 

        totalSlots = slots; 

        count = 0; 

    }  

    void parkVehicle() { 

        if (count >= totalSlots) { 

            cout << "Parking Lot is Full!" << endl; 

            return; 

        } 

  

        cout << "Enter Vehicle Number: "; 

        cin >> vehicleNumber[count]; 

        cout << "Enter Vehicle Type (Car/Bike/Truck): "; 

        cin >> vehicleType[count]; 

        count++; 

        cout << "Vehicle Parked Successfully!" << endl; 

    } 

    void removeVehicle() { 

        string number; 

        cout << "Enter Vehicle Number to Remove: "; 

        cin >> number; 

        bool found = false; 

        for (int i = 0; i < count; i++) { 

            if (vehicleNumber[i] == number) { 

                found = true; 

                for (int j = i; j < count - 1; j++) { 

                    vehicleNumber[j] = vehicleNumber[j + 1]; 

                    vehicleType[j] = vehicleType[j + 1]; 

                } 

                count--; 

                cout << "Vehicle Removed Successfully!" << endl; 

              break; 

            } 

        } 

        if (!found) { 

            cout << "Vehicle Not Found!" << endl; 

        } 

    } 

     void displayVehicles() { 

        if (count == 0) { 

            cout << "No Vehicles Parked." << endl; 

            return; 

        } 

        cout << "\nParked Vehicles:\n"; 

        for (int i = 0; i < count; i++) { 

            cout << i + 1 << ". " 

                 << "Number: " << vehicleNumber[i] 

                 << " | Type: " << vehicleType[i] << endl; 

        } 

    } 

    void availableSlots() { 

        cout << "Available Slots: " << totalSlots - count << endl; 

    } 

};  

int main() { 

    ParkingLot p(10); 

    int choice; 

    do { 

        cout << "\n===== Parking Management System =====\n"; 

        cout << "1. Park Vehicle\n"; 

        cout << "2. Remove Vehicle\n"; 

        cout << "3. Display Parked Vehicles\n"; 

        cout << "4. Check Available Slots\n"; 

        cout << "5. Exit\n"; 

        cout << "Enter Choice: "; 

        cin >> choice; 

        switch (choice) { 

        case 1: 

            p.parkVehicle(); 

            break; 

        case 2: 

            p.removeVehicle(); 

            break; 

        case 3: 

            p.displayVehicles(); 

            break; 

        case 4: 

            p.availableSlots(); 

            break; 

        case 5: 

            cout << "Exiting Program..." << endl; 

            break; 

        default: 

            cout << "Invalid Choice!" << endl; 

        } 

    } while (choice != 5); 

    return 0; 

} 
