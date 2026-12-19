import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("shipping_data.json")

VALID_STATUSES = [
    "pending",
    "packed",
    "dispatched",
    "in_transit",
    "delivered",
    "cancelled"
]


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, list):
            return [
                item for item in data
                if isinstance(item, dict)
                and isinstance(item.get("id"), int)
            ]
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not read shipment data.")

    return []


def save_data(shipments):
    DATA_FILE.write_text(
        json.dumps(shipments, indent=4),
        encoding="utf-8"
    )


def generate_tracking_number(shipments):
    highest_id = max(
        (item.get("id", 0) for item in shipments),
        default=0
    )
    return f"SHP-{highest_id + 1:05d}"


def add_shipment(shipments):
    recipient = input("Recipient name: ").strip()
    destination = input("Delivery destination: ").strip()
    description = input("Package description: ").strip()

    if not recipient or not destination or not description:
        print("All shipment fields are required.")
        return

    try:
        weight = float(input("Package weight (kg): "))
        if weight <= 0:
            print("Weight must be greater than zero.")
            return
    except ValueError:
        print("Please enter a valid weight.")
        return

    shipment = {
        "id": max(
            (item.get("id", 0) for item in shipments),
            default=0
        ) + 1,
        "tracking_number": generate_tracking_number(shipments),
        "recipient": recipient,
        "destination": destination,
        "description": description,
        "weight": weight,
        "status": "pending",
        "created_at": datetime.now().strftime("%Y-%m-%d %H:%M")
    }

    shipments.append(shipment)
    save_data(shipments)

    print("Shipment created successfully.")
    print(f"Tracking number: {shipment['tracking_number']}")


def list_shipments(shipments):
    if not shipments:
        print("No shipments found.")
        return

    print("\nSHIPMENT REGISTER")

    for item in shipments:
        print("-" * 45)
        print(f"Tracking: {item.get('tracking_number', 'N/A')}")
        print(f"Recipient: {item.get('recipient', 'N/A')}")
        print(f"Destination: {item.get('destination', 'N/A')}")
        print(f"Package: {item.get('description', 'N/A')}")
        print(f"Weight: {item.get('weight', 0)} kg")
        print(f"Status: {item.get('status', 'N/A')}")


def update_status(shipments):
    tracking = input("Enter tracking number: ").strip().upper()

    shipment = next(
        (
            item for item in shipments
            if item.get("tracking_number", "").upper() == tracking
        ),
        None
    )

    if shipment is None:
        print("Shipment not found.")
        return

    print("\nAVAILABLE STATUSES")
    for index, status in enumerate(VALID_STATUSES, start=1):
        print(f"{index}. {status}")

    choice = input("Select a new status: ").strip()

    try:
        selected = int(choice)
        if selected < 1 or selected > len(VALID_STATUSES):
            raise ValueError
    except ValueError:
        print("Invalid status selection.")
        return

    shipment["status"] = VALID_STATUSES[selected - 1]
    shipment["updated_at"] = datetime.now().strftime("%Y-%m-%d %H:%M")

    save_data(shipments)
    print("Shipment status updated successfully.")


def search_shipment(shipments):
    keyword = input("Enter tracking number or recipient: ").strip().lower()

    if not keyword:
        print("Search value cannot be empty.")
        return

    results = [
        item for item in shipments
        if keyword in item.get("tracking_number", "").lower()
        or keyword in item.get("recipient", "").lower()
    ]

    if not results:
        print("No matching shipments found.")
        return

    print("\nSEARCH RESULTS")
    for item in results:
        print(
            f"{item.get('tracking_number')} | "
            f"{item.get('recipient')} | "
            f"{item.get('destination')} | "
            f"{item.get('status')}"
        )


def delivery_summary(shipments):
    if not shipments:
        print("No shipment data available.")
        return

    counts = {status: 0 for status in VALID_STATUSES}

    for item in shipments:
        status = item.get("status", "pending")
        if status in counts:
            counts[status] += 1

    print("\nDELIVERY SUMMARY")
    print(f"Total shipments: {len(shipments)}")

    for status, count in counts.items():
        print(f"{status.title()}: {count}")

    completed = counts["delivered"]
    percentage = (completed / len(shipments)) * 100

    print(f"Delivery completion rate: {percentage:.1f}%")


def main():
    shipments = load_data()

    while True:
        print("\nWAREHOUSE SHIPPING DISPATCH MANAGER")
        print("1. Register shipment")
        print("2. View all shipments")
        print("3. Update shipment status")
        print("4. Search shipment")
        print("5. View delivery summary")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_shipment(shipments)
        elif choice == "2":
            list_shipments(shipments)
        elif choice == "3":
            update_status(shipments)
        elif choice == "4":
            search_shipment(shipments)
        elif choice == "5":
            delivery_summary(shipments)
        elif choice == "6":
            print("Shipping manager closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
