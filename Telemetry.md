## gRally telemetry interface

here is the typo struct exported in the shared memory called **gRally_T**
```cpp
struct InfoWheel 
{
    float mPressure;            // bar
    float mTreadTemperature[3]; // Celsius e/c/i
    float mCoreTemperature;     // Celsius
    float mWetRate;             // 0.0 ~ 1.0 dry = 0, wet = 1
};

struct gRally_Telemetry
{
    float mYawRate;         // Yaw rad
    float mRollRate;        // Roll rad
    float mPitchRate;       // Pitch rad
    float mLongAccel;       // Longitudinal acceleration m/s^2
    float mLatAccel;        // Lateral acceleration m/s^2
    float mVertAccel;       // Vertical acceleration m/s^2
    float mVelocityX;       // X velocity, m/s
    float mVelocityY;       // Y velocity, m/s
    float mVelocityZ;       // Z velocity, m/s

    float mEngineRPM;       // Engine RPM
    float mCarSpeed;        // meters per second

    float mGear;            // gear number = reverse, 0 = neutral, 1 = first gear..
    float mRedLine;         // redline start rpm
    float mMaxEngineRPM;    // Max engine rpm
    float mMaxGear;         // max gears of current car     
    float mFrontBrakeBias;  // front brake bias 0.0 ~ 1.0
    float mRearBrakebias;   // rear brake bias 0.0 ~ 1.0

    InfoWheel mWheel[4];    // see the wheels info struct

    float mThrottle;        // throttle 0.0 ~ 1.0
    float mBrake;           // brake 0.0 ~ 1.0
    float mHandBrake;       // Handbrake 0.0 ~ 1.0
    float mClutch;          // clutch 0.0 ~ 1.0
    float mSteer;           // steer -1.0 ~ 1.0

    float mAmbientTemp;     // temperature (Celsius)
    float mTrackTemp;       // temperature (Celsius)
    float mWetRate          // global wet rate: 0.0 ~ 1.0 dry = 0, wet = 1

    float mCloudCoverage;   // 0.0 ~ 1.0 clear = 0, cloudy = 1
    float mTrackSize;       // track lenght meters
    float mDistDone;        // distance done meters
    float mCountdown;       // 5 to 0, -1 before the start
    float mHeadLights;      // is headlights on? 0 or 1
    float mIsOnTrack;       // paused 0 or 1
    float mTimeElapsed;     // Seconds.  -1.0 = none    global elapsed time or session elapsed time 
    float mCurSector;       // sector number 0 to 3 (-1 before the start)
    float mStageDone;       // 0 running, 1 stage done
}
```

basically is a float array: here is the tabular representation
|#|value|desc|
|-|----|----|
| 0|mYawRate         |Yaw rad         |
| 1|mRollRate        |Roll rad         |
| 2|mPitchRate       |Pitch rad         |
| 3|mLongAccel       |Longitudinal acceleration m/s^2         |
| 4|mLatAccel        |Lateral acceleration m/s^2         |
| 5|mVertAccel       |Vertical acceleration m/s^2         |
| 6|mVelocityX       |X velocity, m/s         |
| 7|mVelocityY       |Y velocity, m/s         |
| 8|mVelocityZ       |Z velocity, m/s         |
| 9|mEngineRPM       |Engine RPM         |
| 10|mCarSpeed        |meters per second         |
| 11|mGear            |gear number = reverse, 0 = neutral, 1 = first gear..         |
| 12|mRedLine         |redline start rpm         |
| 13|mMaxEngineRPM    |Max engine rpm         |
| 14|mMaxGear         |max gears of current car              |
| 15|mFrontBrakeBias  |front brake bias 0.0 ~ 1.0         |
| 16|mRearBrakebias   |rear brake bias 0.0 ~ 1.0         |
| 17|mWheel4];        |see the wheels info struct         |
| 18|mThrottle        |throttle 0.0 ~ 1.0         |
| 19|mBrake           |brake 0.0 ~ 1.0         |
| 0|mHandBrake       |Handbrake 0.0 ~ 1.0         |
| 0|mClutch          |clutch 0.0 ~ 1.0         |
| 0|mSteer           |steer -1.0 ~ 1.0         |
| 0|mAmbientTemp     |temperature (Celsius)         |
| 0|mTrackTemp       |temperature (Celsius)         |
| 0|mWetRate         |global wet rate: 0.0 ~ 1.0 dry = 0, wet = 1         |
| 0|mCloudCoverage   |0.0 ~ 1.0 clear = 0, cloudy = 1         |
| 0|mTrackSize       |track lenght meters         |
| 0|mDistDone        |distance done meters         |
| 0|mCountdown       |5 to 0, -1 before the start         |
| 0|mHeadLights      |is headlights on? 0 or 1         |
| 0|mIsOnTrack       |paused 0 or 1         |
| 0|mTimeElapsed     |Seconds.  -1.0 = none    global elapsed time or session elapsed time          |
| 0|mCurSector       |sector number 0 to 3 (-1 before the start)         |
| 0|mStageDone       |0 running, 1 stage done         |