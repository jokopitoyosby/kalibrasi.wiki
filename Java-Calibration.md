```
public class FuelVolumeCalculatorLinear {

    public static double calculateFuelVolume(List<AnalogCalibration> calibrations, double inputVoltage) {
        // Tentukan apakah voltage naik atau turun dalam data kalibrasi
        boolean isAscending = calibrations.get(0).getVoltage() < calibrations.get(calibrations.size() - 1).getVoltage();

        // Urutkan data kalibrasi sesuai dengan pola voltage
        calibrations.sort((c1, c2) -> isAscending
                ? Double.compare(c1.getVoltage(), c2.getVoltage())
                : Double.compare(c2.getVoltage(), c1.getVoltage()));

        // Interpolasi linier untuk menghitung volume
        for (int i = 0; i < calibrations.size() - 1; i++) {
            AnalogCalibration lower = calibrations.get(i);
            AnalogCalibration upper = calibrations.get(i + 1);

            if (inputVoltage >= lower.getVoltage() && inputVoltage <= upper.getVoltage()) {
                double slope = (upper.getLiter() - lower.getLiter()) / (upper.getVoltage() - lower.getVoltage());
                return lower.getLiter() + slope * (inputVoltage - lower.getVoltage());
            }
        }

        // Jika inputVoltage tidak dalam rentang
        throw new IllegalArgumentException("Input voltage is out of calibration range");
    }
}

```

Inverse

```
public class FuelVolumeCalculatorInvers {

    public static double calculateFuelVolume(List<AnalogCalibration> calibrations, double inputVoltage) {
        // Pastikan data kalibrasi diurutkan berdasarkan voltage secara menurun
        calibrations.sort((c1, c2) -> Double.compare(c2.getVoltage(), c1.getVoltage()));

        for (int i = 0; i < calibrations.size() - 1; i++) {
            AnalogCalibration lower = calibrations.get(i + 1);
            AnalogCalibration upper = calibrations.get(i);

            if (inputVoltage <= upper.getVoltage() && inputVoltage >= lower.getVoltage()) {
                // Interpolasi linier
                double slope = (upper.getLiter() - lower.getLiter()) / (upper.getVoltage() - lower.getVoltage());
                return lower.getLiter() + slope * (inputVoltage - lower.getVoltage());
            }
        }

        // Jika inputVoltage tidak dalam rentang
        throw new IllegalArgumentException("Input voltage is out of calibration range");
    }
}

```