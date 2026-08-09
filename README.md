# Predictive-Vehicle-Maintenance-Sensor-Network
An IoT-based predictive vehicle maintenance system that collects real-time sensor data to monitor vehicle health and detect potential component failures before they occur. Real-time sensor network and telemetry platform for tracking vehicle metrics, predicting mechanical issues, and enabling proactive maintenance schedules.



import random
import time
from datetime import datetime

# Simulated sensor threshold limits for vehicle health
THRESHOLDS = {
    "engine_temp_c": 105.0,   # High temperature alert above 105°C
    "oil_pressure_psi": 25.0,  # Low pressure alert below 25 PSI
    "vibration_g": 2.5        # Excessive vibration alert above 2.5g
}

def read_sensor_data():
    """Simulates real-time telemetry from vehicle sensor nodes."""
    return {
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "engine_temp_c": round(random.uniform(85.0, 115.0), 2),
        "oil_pressure_psi": round(random.uniform(20.0, 50.0), 2),
        "vibration_g": round(random.uniform(0.5, 3.5), 2)
    }

def analyze_telemetry(data):
    """Analyzes incoming telemetry against safety thresholds."""
    anomalies = []
    
    if data["engine_temp_c"] > THRESHOLDS["engine_temp_c"]:
        anomalies.append(f"HIGH ENGINE TEMP: {data['engine_temp_c']}°C")
        
    if data["oil_pressure_psi"] < THRESHOLDS["oil_pressure_psi"]:
        anomalies.append(f"LOW OIL PRESSURE: {data['oil_pressure_psi']} PSI")
        
    if data["vibration_g"] > THRESHOLDS["vibration_g"]:
        anomalies.append(f"HIGH VIBRATION DETECTED: {data['vibration_g']}g")
        
    return anomalies

def main():
    print("Starting Predictive Vehicle Maintenance Sensor Network...")
    print("Monitoring real-time telemetry stream...\n")
    
    try:
        while True:
            telemetry = read_sensor_data()
            issues = analyze_telemetry(telemetry)
            
            status = "CRITICAL" if issues else "HEALTHY"
            print(f"[{telemetry['timestamp']}] Status: {status}")
            print(f"  Telemetry: Temp={telemetry['engine_temp_c']}°C | Oil={telemetry['oil_pressure_psi']}PSI | Vib={telemetry['vibration_g']}g")
            
            if issues:
                for issue in issues:
                    print(f"  ⚠️  ALERT: {issue}")
            print("-" * 60)
            
            time.sleep(2)
            
    except KeyboardInterrupt:
        print("\nMonitoring stopped.")

if __name__ == "__main__":
    main()
