```
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Objects;
import java.util.Random;
import java.util.Scanner;
import java.util.Set;
import java.util.stream.Collectors;

/**
 * Score points by scanning valuable fish faster than your opponent.
 **/
class Drone {
    Integer id;
    Coordonnees coordonnees;
    Set<Integer> poissonsScannes;
    int battery = 0;
    List<RadarBip> allRadarBips = new ArrayList<>();
    Integer trackedFish;
    int phase = 0;
    String message = "";

    public Drone(Integer id, int battery, Coordonnees coordonnees) {
        this.id = id;
        this.battery = battery;
        this.coordonnees = coordonnees;
        this.poissonsScannes = new HashSet<>();
    }

    @Override
    public String toString() {
        return "Drone{" +
            "id=" + id +
            "phase=" + phase +
            ", coordonnees=" + coordonnees +
            ", poissonsScannes=" + poissonsScannes +
            ", battery=" + battery +
            '}';
    }

    public Coordonnees getNextCoordonnees(Coordonnees dest) {
        var x = this.coordonnees.x;
        var y = this.coordonnees.y;
        var xd = dest.x;
        var yd = dest.y;
        var v = 600;
        var vt = Math.sqrt(Math.pow(xd - x, 2) + Math.pow(yd - y, 2));

        var x1 = (int) (v * (xd - x) / vt + x);
        var y1 = (int) (v * (yd - y) / vt + y);

        return new Coordonnees(x1, y1);
    }
}

class Creature {
    Integer id;
    Coordonnees coordonnees;
    Coordonnees vitesse;
    int type;
    int color;

    public Creature(Integer id, Coordonnees coordonnees, int type, int color) {
        this.id = id;
        this.coordonnees = coordonnees;
        this.type = type;
        this.color = color;
        this.vitesse = new Coordonnees(0, 0);
    }

    @Override
    public String toString() {
        return "Creature{" +
            "id=" + id +
            ", coordonnees=" + coordonnees +
            ", type=" + type +
            ", color=" + color +
            '}';
    }

    public Coordonnees getNextCoordonnees() {
        return new Coordonnees(this.coordonnees.x + this.vitesse.x, this.coordonnees.y + this.vitesse.y);
    }
}

class Coordonnees {
    Integer x;
    Integer y;

    public Coordonnees(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public Coordonnees() {
        this.x = null;
        this.y = null;
    }

    @Override
    public String toString() {
        return "x=" + x + ", y=" + y;
    }
}

class RadarBip {
    Integer droneId;
    Integer creatureId;
    String radar;

    public RadarBip(Integer droneId, Integer creature, String radar) {
        this.droneId = droneId;
        this.creatureId = creature;
        this.radar = radar;
    }

    @Override
    public String toString() {
        return "RadarBip{" +
            "droneId=" + droneId +
            ", creature=" + creatureId +
            ", radar='" + radar + '\'' +
            '}';
    }
}

class Player {

    public static void main(String args[]) throws Exception {
        Scanner in = new Scanner(System.in);

        var myDrones = new ArrayList<Drone>();
        var creatures = new HashSet<Creature>();

        // Variables gloables
        Integer ID_DRONE_1 = 9999;
        Integer ID_DRONE_2 = 9999;
        var isDebug = false;

        /**
         * Tous les poissons
         *
         */
        int creatureCount = in.nextInt();
        for (int i = 0; i < creatureCount; i++) {
            int creatureId = in.nextInt();
            int color = in.nextInt();
            int type = in.nextInt();
            creatures.add(new Creature(creatureId, new Coordonnees(), type, color));
        }

        // game loop
        while (true) {

            /**
             * LECTURE DES ENTRÉES
             *
             */
            int myScore = in.nextInt();
            int foeScore = in.nextInt();

            // Poissons déjà scanés
            int myScanCount = in.nextInt();
            List<Integer> myScannedFishes = new ArrayList<>();
            for (int i = 0; i < myScanCount; i++) {
                int creatureId = in.nextInt();
                myScannedFishes.add(creatureId);
            }
            int foeScanCount = in.nextInt();
            for (int i = 0; i < foeScanCount; i++) {
                int creatureId = in.nextInt();
            }

            // Drone
            int myDroneCount = in.nextInt();
            for (int i = 0; i < myDroneCount; i++) {
                int droneId = in.nextInt();
                int droneX = in.nextInt();
                int droneY = in.nextInt();
                int emergency = in.nextInt();
                int droneBattery = in.nextInt();
                var myDroneOpt = myDrones.stream().filter(d -> d.id == droneId).findFirst();

                if (myDroneOpt.isEmpty()) {
                    if (myDrones.isEmpty())
                        ID_DRONE_1 = droneId;
                    else
                        ID_DRONE_2 = droneId;
                    myDrones.add(new Drone(droneId, droneBattery, new Coordonnees(droneX, droneY)));
                } else {
                    myDroneOpt.get().battery = droneBattery;
                    myDroneOpt.get().coordonnees = new Coordonnees(droneX, droneY);
                }
            }

            int foeDroneCount = in.nextInt();
            for (int i = 0; i < foeDroneCount; i++) {
                int droneId = in.nextInt();
                int droneX = in.nextInt();
                int droneY = in.nextInt();
                int emergency = in.nextInt();
                int battery = in.nextInt();
            }

            // Poissons scannes non sauvegardés :
            int droneScanCount = in.nextInt();
            for (int i = 0; i < droneScanCount; i++) {
                int droneId = in.nextInt();
                int creatureId = in.nextInt();
                var droneOpt = myDrones.stream().filter(d -> d.id == droneId).findFirst();
                droneOpt.ifPresent(drone -> drone.poissonsScannes.add(creatureId));
            }

            // Poissons visibles
            int visibleCreatureCount = in.nextInt();
            Set<Creature> creaturesVisibles = new HashSet<>();
            for (int i = 0; i < visibleCreatureCount; i++) {
                int creatureId = in.nextInt();
                int creatureX = in.nextInt();
                int creatureY = in.nextInt();
                int creatureVx = in.nextInt();
                int creatureVy = in.nextInt();

                var visibleCreature = creatures.stream().filter(c -> c.id == creatureId).findFirst().orElse(null);
                if (visibleCreature == null) {
                    throw new Exception("Poisson visible non présent dans la liste des poissons");
                }
                visibleCreature.coordonnees = new Coordonnees(creatureX, creatureY);
                visibleCreature.vitesse = new Coordonnees(creatureVx, creatureVy);
                creaturesVisibles.add(visibleCreature);
            }

            // Radar
            int radarBlipCount = in.nextInt();
            myDrones.forEach(d -> d.allRadarBips = new ArrayList<>());
            for (int i = 0; i < radarBlipCount; i++) {
                int droneId = in.nextInt();
                int creatureId = in.nextInt();
                String radar = in.next();

                var myDrone = myDrones.stream().filter(d -> d.id == droneId).findFirst().orElse(null);
                if (myDrone == null) {
                    throw new Exception("Drone non initialisé");
                }
                myDrone.allRadarBips.add(new RadarBip(droneId, creatureId, radar));
            }

            /**
             * DÉBUT DU TOUR
             *
             */
            for (int i = 0; i < myDroneCount; i++) {
                var action = "MOVE";
                var myDrone = myDrones.get(i);
                myDrone.message = "";

                // Actions
                List<Creature> visibleMonstres = getVisibleMonstre(myDrone, creaturesVisibles);

                updatePhase(myDrone, ID_DRONE_1, creatures);
                var allScannedNotSavedFished = myDrones.stream().map(d -> d.poissonsScannes).flatMap(Set::stream).collect(Collectors.toSet());
                updateTrackedFish(myDrone, ID_DRONE_1, creatures, myScannedFishes, allScannedNotSavedFished);

                Coordonnees destination;
                if (visibleMonstres.isEmpty()) {
                    destination = getBestCaseDestination(myDrone, ID_DRONE_1);
                } else {
                    destination = getDestination(myDrone, visibleMonstres);
                }
                String light = getLight(myDrone);

                if (isDebug)
                    System.err.println("Drones : " + myDrones);

                System.out.println(action + " " + destination.x + " " + destination.y + " " + light + " " + myDrone.message);
            }
        }
    }

    private static void updateTrackedFish(Drone myDrone, Integer idDrone1, HashSet<Creature> creatures, List<Integer> myScannedFishes, Set<Integer> allScannedNotSavedFished) {
        var ranAway = myDrone.trackedFish != null && !myDrone.allRadarBips.stream().filter(b -> Objects.equals(b.creatureId, myDrone.trackedFish)).toList().isEmpty();

        if (myDrone.poissonsScannes.contains(myDrone.trackedFish) || myScannedFishes.contains(myDrone.trackedFish) || ranAway) {
            myDrone.trackedFish = null;
        }

        var type1 = creatures.stream().filter(c -> c.type == 0 && !myScannedFishes.contains(c.id) && !allScannedNotSavedFished.contains(c.id) && !myDrone.allRadarBips.stream().filter(b -> Objects.equals(b.creatureId, c.id)).toList().isEmpty()).findFirst().orElse(null);
        var type3 = creatures.stream().filter(c -> c.type == 2 && !myScannedFishes.contains(c.id) && !allScannedNotSavedFished.contains(c.id) && !myDrone.allRadarBips.stream().filter(b -> Objects.equals(b.creatureId, c.id)).toList().isEmpty()).findFirst().orElse(null);

        if (type1 != null && !Objects.equals(myDrone.id, idDrone1))
            myDrone.trackedFish = type1.id;
        if (type3 != null && Objects.equals(myDrone.id, idDrone1))
            myDrone.trackedFish = type3.id;

        if (myDrone.trackedFish != null) {
            myDrone.message += "➡ " + myDrone.trackedFish;
        }
    }

    private static Coordonnees getDestination(Drone drone, List<Creature> monstres) {
        var destinations = Arrays.asList("BL", "BR", "TR", "TL");
        var monstreDirections = new ArrayList<String>();
        for (var m : monstres) {
            var monstreDirection = "";
            if (drone.coordonnees.y > m.coordonnees.y) {
                monstreDirection += "T";
            } else {
                monstreDirection += "B";
            }
            if (drone.coordonnees.x > m.coordonnees.x) {
                monstreDirection += "L";
            } else {
                monstreDirection += "R";
            }
            monstreDirections.add(monstreDirection);
        }

        drone.message = monstreDirections.toString();

        boolean canGo;
        var nextDest = "";
        int it = 0;
        do {
            nextDest = destinations.get(new Random().nextInt(destinations.size()));
            canGo = !monstreDirections.contains(nextDest);
            it++;
        } while (!canGo && it < 5);

        if (nextDest.equals("BL")) {
            drone.message += "Going BL";
            return new Coordonnees(drone.coordonnees.x - 600, drone.coordonnees.y + 600);
        } else if (nextDest.equals("BR")) {
            drone.message += "Going BR";
            return new Coordonnees(drone.coordonnees.x + 600, drone.coordonnees.y + 600);
        } else if (nextDest.equals("TR")) {
            drone.message += "Going TR";
            return new Coordonnees(drone.coordonnees.x + 600, drone.coordonnees.y - 600);
        } else if (nextDest.equals("TL")) {
            drone.message += "Going TL";
            return new Coordonnees(drone.coordonnees.x - 600, drone.coordonnees.y + 600);
        } else {
            System.err.println("NO WAY OUT !!!");
            return new Coordonnees(drone.coordonnees.x, 0);
        }
    }

    private static Coordonnees getBestCaseDestination(Drone drone, int idDrone1) {
        var destination = drone.allRadarBips.stream().filter(b -> Objects.equals(b.creatureId, drone.trackedFish)).map(b -> b.radar).findFirst().orElse("No-tracked-Fish");
        drone.message += destination;
        if (drone.phase == 0) {
            return switch (destination) {
                case "BL" -> new Coordonnees(drone.coordonnees.x - 600, drone.coordonnees.y + 600);
                case "BR" -> new Coordonnees(drone.coordonnees.x + 600, drone.coordonnees.y + 600);
                case "TR" -> new Coordonnees(drone.coordonnees.x + 600, drone.coordonnees.y - 600);
                case "TL" -> new Coordonnees(drone.coordonnees.x - 600, drone.coordonnees.y - 600);
                default -> new Coordonnees(drone.coordonnees.x, 0);
            };
        } else {
            return new Coordonnees(drone.coordonnees.x, 0);
        }
    }

    private static List<Creature> getVisibleMonstre(Drone drone, Set<Creature> visibleCreatures) {
        var visibleMonstres = visibleCreatures.stream().filter(c -> c.type == -1).toList();
        var result = new ArrayList<Creature>();
        for (Creature m : visibleMonstres) {
            var distance = Math.sqrt(Math.pow(drone.coordonnees.x - m.coordonnees.x, 2) + Math.pow(drone.coordonnees.y - m.coordonnees.y, 2));
            if (distance < 2300) {
                result.add(m);
            }
        }
        for (int i = 0; i < result.size(); i++) {
            drone.message += "\uD83D\uDC7F";
        }
        return result;
    }

    private static void updatePhase(Drone drone, Integer idDrone1, HashSet<Creature> creatures) {
        var hasCreatureType0 = !drone.allRadarBips.stream().filter(b -> creatures.stream().filter(c -> c.type == 0).map(c -> c.id).toList().contains(b.creatureId)).toList().isEmpty();
        if (!Objects.equals(drone.id, idDrone1) && drone.phase == 0 && !hasCreatureType0) {
            drone.phase = 1;
        }

        if (drone.phase == 0 && (drone.coordonnees.y > 8500)) {
            drone.phase = 1;
        }
        if (drone.phase == 1 && drone.coordonnees.y < 499) {
            drone.phase = 0;
        }
        drone.message += drone.phase;
    }

    private static String getLight(Drone drone) {
            return (drone.battery > 5 && drone.coordonnees.y > 2500) ? "1" : "0";
    }


    // Historique

    private static Coordonnees getDestinationAccordingToRadar(String mostFishesDirection, Coordonnees droneCoordonnes) {
        var destination = new Coordonnees();
        switch (mostFishesDirection) {
            case "TL":
                destination.x = 0;
                destination.y = 0;
                break;
            case "TR":
                destination.x = 10000;
                destination.y = 0;
                break;
            case "BL":
                destination.x = 0;
                destination.y = 10000;
                break;
            case "BR":
                destination.x = 10000;
                destination.y = 10000;
                break;
            case "T":
                destination.x = droneCoordonnes.x;
                destination.y = 0;
                break;
            default:
                destination.x = 10000;
                destination.y = 90000;
                break;
        }
        return destination;
    }

    private static void increment(Coordonnees coord) {
        if (coord.x > 0 && coord.x < 1000 && coord.y > 0 && coord.y < 9000) {
            coord.y += 100;
        } else if (coord.x > 0 && coord.x < 9000 && coord.y > 9000 && coord.y < 10000) {
            coord.x += 100;
        } else if (coord.x > 9000 && coord.x < 10000 && coord.y > 1000 && coord.y < 10000) {
            coord.y -= 100;
        } else if (coord.x > 1000 && coord.x < 10000 && coord.y < 1000 && coord.y > 0) {
            coord.x -= 100;
        } else {
            coord.x = 5000;
            coord.y = 5000;
        }
    }

    private static Coordonnees OLDgetDestination(Drone drone, List<Creature> visibleMonstres) {
        var res = new Coordonnees();

        // Destination avec monstre
        if (!visibleMonstres.isEmpty()) {
            var monstreNextCoord = visibleMonstres.stream().map(Creature::getNextCoordonnees).toList();
            var dist = Math.sqrt(Math.pow(visibleMonstres.get(0).coordonnees.x - drone.getNextCoordonnees(res).x, 2) + Math.pow(visibleMonstres.get(0).coordonnees.y - drone.getNextCoordonnees(res).y, 2));
            drone.message = "Distance : " + dist;
            var willCollide = false;
            int index = 0;
            do {
                willCollide = false;
                var droneNextCoord = drone.getNextCoordonnees(res);
                for (var m : monstreNextCoord) {
                    var d = Math.sqrt(Math.pow(m.x - droneNextCoord.x, 2) + Math.pow(m.y - droneNextCoord.y, 2));
                    if (d < 600)
                        willCollide = true;
                }
                if (willCollide) {
                    increment(res);
                }
                index++;
                if (index > 1000)
                    break;
            } while (willCollide);

        }
        return res;
    }
}

```