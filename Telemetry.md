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
    float mRearBrakeBias;   // rear brake bias 0.0 ~ 1.0
    float mCogX;            // X car COG position
    float mCogY;            // Y car COG position UP
    float mCogZ;            // Z car COG position

    InfoWheel mWheel[4];    // see the wheels info struct

    float mThrottle;        // throttle 0.0 ~ 1.0
    float mBrake;           // brake 0.0 ~ 1.0
    float mHandBrake;       // Handbrake 0.0 ~ 1.0
    float mClutch;          // clutch 0.0 ~ 1.0
    float mSteer;           // steer -1.0 ~ 1.0

    float mAmbientTemp;     // temperature Celsius
    float mTrackTemp;       // temperature Celsius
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

| #  | value           | desc                                                                |
| -- | --------------- | --------------------------------------------------------------------|
| 0  | mYawRate        | Yaw rad                                                             |
| 1  | mRollRate       | Roll rad                                                            |
| 2  | mPitchRate      | Pitch rad                                                           |
| 3  | mLongAccel      | Longitudinal acceleration m/s^2                                     |
| 4  | mLatAccel       | Lateral acceleration m/s^2                                          |
| 5  | mVertAccel      | Vertical acceleration m/s^2                                         |
| 6  | mVelocityX      | X velocity, m/s                                                     |
| 7  | mVelocityY      | Y velocity, m/s                                                     |
| 8  | mVelocityZ      | Z velocity, m/s                                                     |
| 9  | mEngineRPM      | Engine RPM                                                          |
| 10 | mCarSpeed       | meters per second                                                   |
| 11 | mGear           | gear number = reverse, 0 = neutral, 1 = first gear..                |
| 12 | mRedLine        | redline start rpm                                                   |
| 13 | mMaxEngineRPM   | Max engine rpm                                                      |
| 14 | mMaxGear        | max gears of current car                                            |
| 15 | mFrontBrakeBias | front brake bias 0.0 ~ 1.0                                          |
| 16 | mRearBrakeBias  | rear brake bias 0.0 ~ 1.0                                           |
| 17 | mCogX           | X car COG position                                                  |
| 18 | mCogY           | Y car COG position *(UP)*                                           |
| 19 | mCogZ           | Z car COG position                                                  |
| 20 | FL_mPressure    | Tyre FL bar                                                         |
| 21 | FL_mTreadTemp_e | Tyre FL Celsius                                                     |
| 22 | FL_mTreadTemp_c | Tyre FL Celsius                                                     |
| 23 | FL_mTreadTemp_i | Tyre FL Celsius                                                     |
| 24 | FL_mCoreTemp    | Tyre FL Celsius                                                     |
| 25 | FL_mWetRate     | Tyre FL 0.0 ~ 1.0 dry = 0, wet = 1                                  |
| 26 | FR_mPressure    | Tyre FR bar                                                         |
| 27 | FR_mTreadTemp_e | Tyre FR Celsius                                                     |
| 28 | FR_mTreadTemp_c | Tyre FR Celsius                                                     |
| 29 | FR_mTreadTemp_i | Tyre FR Celsius                                                     |
| 30 | FR_mCoreTemp    | Tyre FR Celsius                                                     |
| 31 | FR_mWetRate     | Tyre FR 0.0 ~ 1.0 dry = 0, wet = 1                                  |
| 32 | RL_mPressure    | Tyre RL bar                                                         |
| 33 | RL_mTreadTemp_e | Tyre RL Celsius                                                     |
| 34 | RL_mTreadTemp_c | Tyre RL Celsius                                                     |
| 35 | RL_mTreadTemp_i | Tyre RL Celsius                                                     |
| 36 | RL_mCoreTemp    | Tyre RL Celsius                                                     |
| 37 | RL_mWetRate     | Tyre RL 0.0 ~ 1.0 dry = 0, wet = 1                                  |
| 38 | RR_mPressure    | Tyre RR bar                                                         |
| 39 | RR_mTreadTemp_e | Tyre RR Celsius                                                     |
| 40 | RR_mTreadTemp_c | Tyre RR Celsius                                                     |
| 41 | RR_mTreadTemp_i | Tyre RR Celsius                                                     |
| 42 | RR_mCoreTemp    | Tyre RR Celsius                                                     |
| 43 | RR_mWetRate     | Tyre RR 0.0 ~ 1.0 dry = 0, wet = 1                                  |
| 44 | mThrottle       | throttle 0.0 ~ 1.0                                                  |
| 45 | mBrake          | brake 0.0 ~ 1.0                                                     |
| 46 | mHandBrake      | Handbrake 0.0 ~ 1.0                                                 |
| 47 | mClutch         | clutch 0.0 ~ 1.0                                                    |
| 48 | mSteer          | steer -1.0 ~ 1.0                                                    |
| 49 | mAmbientTemp    | temperature (Celsius)                                               |
| 50 | mTrackTemp      | temperature (Celsius)                                               |
| 51 | mWetRate        | global wet rate: 0.0 ~ 1.0 dry = 0, wet = 1                         |
| 52 | mCloudCoverage  | 0.0 ~ 1.0 clear = 0, cloudy = 1                                     |
| 53 | mTrackSize      | track lenght meters                                                 |
| 54 | mDistDone       | distance done meters                                                |
| 55 | mCountdown      | 5 to 0, -1 before the start                                         |
| 56 | mHeadLights     | is headlights on? 0 or 1                                            |
| 57 | mIsOnTrack      | paused 0 or 1                                                       |
| 58 | mTimeElapsed    | Seconds.  -1.0 = none    global elapsed time or session elapsed time|
| 59 | mCurSector      | sector number 0 to 3 (-1 before the start)                          |
| 60 | mStageDone      | 0 running, 1 stage done                                             |