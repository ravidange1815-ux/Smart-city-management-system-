import java.util.*;

abstract class CityService {
    protected String serviceName;
    public CityService(String serviceName) { this.serviceName = serviceName; }
    public abstract void evaluateAndAct();
    public abstract void displayStatus();
}

class TrafficManagement extends CityService {
    private Map<String, Integer> vehicles = new LinkedHashMap<>();
    private Map<String, String> signals = new LinkedHashMap<>();

    public TrafficManagement() {
        super("Traffic Management System");
        updateTraffic("Central Square", 85);
        updateTraffic("Tech Park Road", 30);
        updateTraffic("Station Circle", 60);
    }

    public void updateTraffic(String junction, int count) {
        vehicles.put(junction, count);
        if (count > 70) signals.put(junction, "GREEN (90s - High Congestion)");
        else if (count >= 40) signals.put(junction, "GREEN (45s - Moderate Flow)");
        else signals.put(junction, "YELLOW/RED (20s - Low Traffic)");
    }

    public void prioritizeEmergencyRoute(String junction) {
        if (vehicles.containsKey(junction)) {
            signals.put(junction, "GREEN CORRIDOR (Emergency Override)");
            System.out.println("  [Traffic Alert] Green corridor cleared at " + junction + "!");
        }
    }

    @Override
    public void evaluateAndAct() {
        System.out.println("-> Analyzing traffic density across " + vehicles.size() + " junctions...");
        for (String j : vehicles.keySet()) updateTraffic(j, vehicles.get(j));
    }

    @Override
    public void displayStatus() {
        System.out.println("\n--- " + serviceName + " ---");
        for (String j : vehicles.keySet())
            System.out.printf("Junction: %-16s | Vehicles: %-3d | Signal: %s%n", j, vehicles.get(j), signals.get(j));
    }
}

class WasteManagement extends CityService {
    private Map<String, Integer> bins = new LinkedHashMap<>();

    public WasteManagement() {
        super("Smart Waste Management");
        updateBin("Sector 1 (Residential)", 92);
        updateBin("Sector 2 (Market)", 78);
        updateBin("Sector 3 (IT Hub)", 35);
    }

    public void updateBin(String zone, int pct) { bins.put(zone, Math.min(100, Math.max(0, pct))); }

    public void emptyBin(String zone) {
        if (bins.containsKey(zone)) {
            bins.put(zone, 0);
            System.out.println("  [Waste Update] " + zone + " bin emptied (0%).");
        } else System.out.println("  [Error] Zone not found.");
    }

    @Override
    public void evaluateAndAct() {
        List<String> dispatch = new ArrayList<>();
        for (Map.Entry<String, Integer> e : bins.entrySet())
            if (e.getValue() >= 75) dispatch.add(e.getKey());
        System.out.println(dispatch.isEmpty() ? "-> [Waste Info] All bins normal."
                : "-> [Waste Action] Trucks dispatched to: " + dispatch);
    }

    @Override
    public void displayStatus() {
        System.out.println("\n--- " + serviceName + " ---");
        for (Map.Entry<String, Integer> e : bins.entrySet())
            System.out.printf("Zone: %-22s | Fill: %3d%% | %s%n", e.getKey(), e.getValue(),
                    e.getValue() >= 75 ? "CRITICAL (Pickup Needed)" : "NORMAL");
    }
}

class EmergencyIncident implements Comparable<EmergencyIncident> {
    String type, location;
    int severity;
    public EmergencyIncident(String type, String location, int severity) {
        this.type = type; this.location = location; this.severity = severity;
    }
    @Override public int compareTo(EmergencyIncident o) { return Integer.compare(this.severity, o.severity); }
    @Override public String toString() {
        String lvl = (severity == 1) ? "CRITICAL" : (severity == 2 ? "HIGH" : "MODERATE");
        return "[" + lvl + "] " + type + " at " + location;
    }
}

class EmergencyServices extends CityService {
    private PriorityQueue<EmergencyIncident> queue = new PriorityQueue<>();
    private TrafficManagement trafficRef;

    public EmergencyServices(TrafficManagement trafficRef) {
        super("Emergency Response System");
        this.trafficRef = trafficRef;
        reportIncident("Medical Emergency", "Central Square", 1);
    }

    public void reportIncident(String type, String loc, int sev) { queue.add(new EmergencyIncident(type, loc, sev)); }

    @Override
    public void evaluateAndAct() {
        if (queue.isEmpty()) { System.out.println("-> [Emergency Info] No active emergencies."); return; }
        EmergencyIncident top = queue.poll();
        System.out.println("-> [Emergency Dispatch] Responding to -> " + top);
        if (top.severity == 1) trafficRef.prioritizeEmergencyRoute(top.location);
    }

    @Override
    public void displayStatus() {
        System.out.println("\n--- " + serviceName + " ---");
        if (queue.isEmpty()) System.out.println("Active Incidents: None");
        else for (EmergencyIncident inc : queue) System.out.println("  * " + inc);
    }
}

class PublicUtilities extends CityService {
    private double gridLoadMW = 435.0, maxMW = 500.0, waterPct = 68.0;
    private String mode = "STANDARD";

    public PublicUtilities() { super("Public Utilities (Power & Water)"); }
    public void updateReadings(double mw, double water) { this.gridLoadMW = mw; this.waterPct = water; }

    @Override
    public void evaluateAndAct() {
        double ratio = (gridLoadMW / maxMW) * 100;
        if (ratio > 85.0) {
            mode = "ECO-SAVER (Streetlights dimmed 30%, Solar ON)";
            System.out.printf("-> [Utility Alert] High load (%.1f%%). Switched to ECO-SAVER.%n", ratio);
        } else {
            mode = "STANDARD";
            System.out.printf("-> [Utility Info] Power stable (%.1f%%).%n", ratio);
        }
        if (waterPct < 30.0) System.out.println("  [Water Alert] Low reservoir (" + waterPct + "%). Backup pumps ON.");
    }

    @Override
    public void displayStatus() {
        System.out.println("\n--- " + serviceName + " ---");
        System.out.printf("Power Grid: %.1f/%.1f MW | Mode: %s | Water: %.1f%%%n", gridLoadMW, maxMW, mode, waterPct);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        TrafficManagement traffic = new TrafficManagement();
        WasteManagement waste = new WasteManagement();
        EmergencyServices emergency = new EmergencyServices(traffic);
        PublicUtilities utilities = new PublicUtilities();
        List<CityService> services = Arrays.asList(traffic, waste, emergency, utilities);

        int choice;
        do {
            System.out.println("\n=== SMART CITY MANAGEMENT SYSTEM ===");
            System.out.println("1. View City Dashboard   2. Run Decision Engine");
            System.out.println("3. Update Traffic        4. Update/Empty Waste Bin");
            System.out.println("5. Report Emergency      6. Update Power & Water   0. Exit");
            System.out.print("Choice: ");
            while (!sc.hasNextInt()) { sc.next(); System.out.print("Enter a number: "); }
            choice = sc.nextInt(); sc.nextLine();

            switch (choice) {
                case 1: for (CityService s : services) s.displayStatus(); break;
                case 2: for (CityService s : services) s.evaluateAndAct(); break;
                case 3:
                    System.out.print("Junction Name: "); String j = sc.nextLine();
                    System.out.print("Vehicle Count: "); traffic.updateTraffic(j, sc.nextInt());
                    break;
                case 4:
                    System.out.print("Zone Name: "); String z = sc.nextLine();
                    System.out.print("1=Update %, 2=Empty Bin: ");
                    if (sc.nextInt() == 1) { System.out.print("Fill %: "); waste.updateBin(z, sc.nextInt()); }
                    else waste.emptyBin(z);
                    break;
                case 5:
                    System.out.print("Type (Fire/Medical): "); String t = sc.nextLine();
                    System.out.print("Location: "); String l = sc.nextLine();
                    System.out.print("Severity (1=Critical, 2=High, 3=Mod): ");
                    emergency.reportIncident(t, l, sc.nextInt());
                    break;
                case 6:
                    System.out.print("Grid Load MW (Max 500): "); double mw = sc.nextDouble();
                    System.out.print("Water Level %: "); utilities.updateReadings(mw, sc.nextDouble());
                    break;
                case 0: System.out.println("System Shutting Down."); break;
                default: System.out.println("Invalid choice!");
            }
        } while (choice != 0);
        sc.close();
    }
}

