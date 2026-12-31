# My-site-
import java.util.ArrayList;
import java.util.Scanner;

// Interface
interface ComplaintOperations {
    void registerComplaint();
    void viewComplaints();
    void searchComplaint();
    void updateComplaint();
    void deleteComplaint();
}

// Parent class
class User {
    protected String name;

    public User(String name) {
        this.name = name;
    }

    public void displayRole() {
        System.out.println("User of Complaint Portal");
    }
}

// Child class - Inheritance
class Customer extends User {

    public Customer(String name) {
        super(name);
    }

    // Method overriding - Polymorphism
    @Override
    public void displayRole() {
        System.out.println("Customer: " + name);
    }
}

// Complaint class - Encapsulation
class Complaint {
    private int id;
    private String customerName;
    private String serviceType;
    private String description;
    private String status;

    public Complaint(int id, String customerName,
                     String serviceType, String description) {
        this.id = id;
        this.customerName = customerName;
        this.serviceType = serviceType;
        this.description = description;
        this.status = "REGISTERED";
    }

    public int getId() {
        return id;
    }

    public String getCustomerName() {
        return customerName;
    }

    public String getServiceType() {
        return serviceType;
    }

    public String getDescription() {
        return description;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public void displayComplaint() {
        System.out.println("\nComplaint ID : " + id);
        System.out.println("Customer     : " + customerName);
        System.out.println("Service      : " + serviceType);
        System.out.println("Description  : " + description);
        System.out.println("Status       : " + status);
        System.out.println("--------------------------------");
    }
}

// Main portal class - Interface implementation
class ComplaintPortal implements ComplaintOperations {

    private ArrayList<Complaint> complaints = new ArrayList<>();
    private Scanner sc;
    private int nextId = 1;

    public ComplaintPortal(Scanner sc) {
        this.sc = sc;
    }

    // Register complaint
    @Override
    public void registerComplaint() {

        System.out.println("\n--- REGISTER COMPLAINT ---");

        System.out.print("Enter customer name: ");
        String name = sc.nextLine().trim();

        System.out.print("Enter service type: ");
        String service = sc.nextLine().trim();

        System.out.print("Enter complaint description: ");
        String description = sc.nextLine().trim();

        if (name.isEmpty() || service.isEmpty()
                || description.isEmpty()) {
            System.out.println("All fields are required!");
            return;
        }

        Complaint c = new Complaint(
                nextId++, name, service, description
        );

        complaints.add(c);

        System.out.println("\nComplaint registered successfully!");
        System.out.println("Your Complaint ID: " + c.getId());
    }

    // View complaints
    @Override
    public void viewComplaints() {

        System.out.println("\n--- ALL COMPLAINTS ---");

        if (complaints.isEmpty()) {
            System.out.println("No complaints available.");
            return;
        }

        for (Complaint c : complaints) {
            c.displayComplaint();
        }
    }

    // Search complaint
    @Override
    public void searchComplaint() {

        System.out.print("\nEnter complaint ID: ");

        try {
            int id = Integer.parseInt(sc.nextLine());

            for (Complaint c : complaints) {
                if (c.getId() == id) {
                    System.out.println("Complaint found!");
                    c.displayComplaint();
                    return;
                }
            }

            System.out.println("Complaint not found.");

        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid number.");
        }
    }

    // Update complaint status
    @Override
    public void updateComplaint() {

        System.out.print("\nEnter complaint ID: ");

        try {
            int id = Integer.parseInt(sc.nextLine());

            for (Complaint c : complaints) {

                if (c.getId() == id) {

                    System.out.println("1. REGISTERED");
                    System.out.println("2. IN_PROGRESS");
                    System.out.println("3. RESOLVED");

                    System.out.print("Choose new status: ");

                    int choice = Integer.parseInt(sc.nextLine());

                    switch (choice) {
                        case 1:
                            c.setStatus("REGISTERED");
                            break;

                        case 2:
                            c.setStatus("IN_PROGRESS");
                            break;

                        case 3:
                            c.setStatus("RESOLVED");
                            break;

                        default:
                            System.out.println("Invalid status choice.");
                            return;
                    }

                    System.out.println("Complaint status updated!");
                    return;
                }
            }

            System.out.println("Complaint not found.");

        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid number.");
        }
    }

    // Delete complaint
    @Override
    public void deleteComplaint() {

        System.out.print("\nEnter complaint ID to delete: ");

        try {
            int id = Integer.parseInt(sc.nextLine());

            for (int i = 0; i < complaints.size(); i++) {
                if (complaints.get(i).getId() == id) {
                    complaints.remove(i);
                    System.out.println("Complaint deleted successfully!");
                    return;
                }
            }

            System.out.println("Complaint not found.");

        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid number.");
        }
    }
}

// Main class
public class OSCP {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        ComplaintPortal portal = new ComplaintPortal(sc);

        Customer customer = new Customer("OSCP Customer");

        System.out.println("==================================");
        System.out.println(" ONLINE SERVICE COMPLAINT PORTAL");
        System.out.println("==================================");

        customer.displayRole();

        int choice;

        do {

            System.out.println("\n========== MAIN MENU ==========");
            System.out.println("1. Register Complaint");
            System.out.println("2. View All Complaints");
            System.out.println("3. Search Complaint");
            System.out.println("4. Update Complaint Status");
            System.out.println("5. Delete Complaint");
            System.out.println("6. Exit");
            System.out.println("===============================");

            System.out.print("Enter your choice: ");

            try {
                choice = Integer.parseInt(sc.nextLine());

                switch (choice) {

                    case 1:
                        portal.registerComplaint();
                        break;

                    case 2:
                        portal.viewComplaints();
                        break;

                    case 3:
                        portal.searchComplaint();
                        break;

                    case 4:
                        portal.updateComplaint();
                        break;

                    case 5:
                        portal.deleteComplaint();
                        break;

                    case 6:
                        System.out.println(
                                "Thank you for using OSCP!"
                        );
                        break;

                    default:
                        System.out.println("Invalid choice!");
                }

            } catch (NumberFormatException e) {
                System.out.println("Enter a valid menu number.");
                choice = 0;
            }

        } while (choice != 6);

        sc.close();
    }
}
