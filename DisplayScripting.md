## Display scripting documentation

TODO

## Example display scripts

### Advanced Battery info

Script:

```
if (CANServer_getAnalysisVar("DisplayOn") < 1) then
    return "1m4s               t0b1000r"
end

local rearTorque = CANServer_getAnalysisVar("RearTorque")
local graphRearTorque = math.floor(math.min(math.max((24) * (rearTorque) / (400), -24), 24))

return "65535c1s -BATTERY STATUS- " .. CANServer_getAnalysisVar("Range") .. "MI "  .. CANServer_getAnalysisVar("uSOE") .. "%SOC   "  .. CANServer_getAnalysisVar("MinBattTemp")*1.8+32 .. "F  " .. CANServer_getAnalysisVar("battTempPct") .. "%   " .. CANServer_getAnalysisVar("EnergyRemaining") .. " OF ".. CANServer_getAnalysisVar("FullPackEnergy") .. "KWHt" .. graphRearTorque .. "b1m1o100r"
```

Analysis signals:
