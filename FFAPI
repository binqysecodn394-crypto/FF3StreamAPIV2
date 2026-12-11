# FF3StreamAPIV2

--==================================================
-- FOOTBALL FUSION 3 - OFFICIAL FUSION API ACCESS
-- STREAMER DATA SCRIPT
--
-- IMPORTANT:
-- Insert the official Fusion API loader above this.
-- This script expects the module to be named FFAPI.
--==================================================

local RunService = game:GetService("RunService")
local Players = game:GetService("Players")

--==================================================
-- SETTINGS
--==================================================

local SETTINGS = {
    PlayerStatsRefreshRate = 5,

    -- Add player Roblox UserIds here when needed.
    TrackedPlayers = {
        -- 123456789,
        -- 987654321,
    },

    PrintGameUpdates = true,
    PrintPlayerStats = true,
    PrintEvents = true,
}

--==================================================
-- CHECK FUSION API
--==================================================

if not FFAPI then
    error("Fusion API was not loaded. Insert the official loader above this script.")
end

local compatible = FFAPI:CheckCompatibility()

if not compatible then
    error("This scripting environment is not compatible with Fusion API.")
end

print("Fusion API connected successfully!")

--==================================================
-- DATA STORAGE
--==================================================

local StreamerData = {
    Game = {},
    PreviousGame = {},
    HomeTeam = {},
    AwayTeam = {},
    Players = {},
    Events = {},
    LastEvents = {},
}

--==================================================
-- HELPER FUNCTIONS
--==================================================

local function safeCall(callback, ...)
    local success, result = pcall(callback, ...)

    if success then
        return result
    end

    warn("Fusion API error:", result)
    return nil
end

local function safeValue(value, fallback)
    if value == nil then
        return fallback or ""
    end

    return value
end

local function formatClock(seconds)
    seconds = tonumber(seconds) or 0

    local minutes = math.floor(seconds / 60)
    local remainingSeconds = math.floor(seconds % 60)

    return string.format("%d:%02d", minutes, remainingSeconds)
end

local function formatQuarter(quarter)
    quarter = tonumber(quarter) or 0

    if quarter == 1 then return "1st" end
    if quarter == 2 then return "2nd" end
    if quarter == 3 then return "3rd" end
    if quarter == 4 then return "4th" end

    if quarter > 4 then
        return "OT " .. tostring(quarter - 4)
    end

    return "Pre-Game"
end

--==================================================
-- GAME VALUES
--==================================================

local function updateGameValues()
    local values = FFAPI.Values
    local oldValues = FFAPI.OldValues

    StreamerData.Game = {
        HomeScore = values.HomeScore,
        AwayScore = values.AwayScore,

        HomeTimeouts = values.HomeTimeouts,
        AwayTimeouts = values.AwayTimeouts,

        Clock = values.Clock,
        ClockFormatted = formatClock(values.Clock),

        PlayClock = values.PlayClock,
        PlayClockFormatted = formatClock(values.PlayClock),

        Quarter = values.Quarter,
        QuarterFormatted = formatQuarter(values.Quarter),

        Status = values.Status,
        Possession = values.Possession,

        HomeStats = values.HomeStats,
        AwayStats = values.AwayStats,

        CurrentDrive = values.CurrentDrive,
    }

    StreamerData.PreviousGame = {
        HomeScore = oldValues.HomeScore,
        AwayScore = oldValues.AwayScore,

        HomeScoredReason = oldValues.HomeScoredReason,
        AwayScoredReason = oldValues.AwayScoredReason,

        HomeTimeouts = oldValues.HomeTimeouts,
        AwayTimeouts = oldValues.AwayTimeouts,

        Clock = oldValues.Clock,
        PlayClock = oldValues.PlayClock,
        Quarter = oldValues.Quarter,
        Status = oldValues.Status,
        Possession = oldValues.Possession,
    }

    if SETTINGS.PrintGameUpdates then
        print(
            "GAME:",
            StreamerData.Game.AwayScore,
            "-",
            StreamerData.Game.HomeScore,
            "|",
            StreamerData.Game.QuarterFormatted,
            "|",
            StreamerData.Game.ClockFormatted
        )
    end
end

--==================================================
-- TEAM INFORMATION
--==================================================

local function updateTeamInformation()
    StreamerData.HomeTeam = {
        Team = FFAPI.HomeTeam,
        Statistics = FFAPI.Values.HomeStats,
        Score = FFAPI.Values.HomeScore,
        Timeouts = FFAPI.Values.HomeTimeouts,
    }

    StreamerData.AwayTeam = {
        Team = FFAPI.AwayTeam,
        Statistics = FFAPI.Values.AwayStats,
        Score = FFAPI.Values.AwayScore,
        Timeouts = FFAPI.Values.AwayTimeouts,
    }
end

--==================================================
-- TEAM PLAYER ACCESS
--==================================================

local function getTeamPlayers(teamType, ignoreBenched)
    return safeCall(function()
        return FFAPI:GetTeamPlayers(teamType, ignoreBenched or false)
    end) or {}
end

local function getTeamQuarterbacks(teamType)
    return safeCall(function()
        return table.pack(FFAPI:GetTeamQuarterbacks(teamType))
    end) or {}
end

local function getPlayerTeam(player)
    return safeCall(function()
        return FFAPI:GetPlayerTeam(player)
    end)
end

local function getPlayerTeamType(player)
    return safeCall(function()
        return FFAPI:GetPlayerTeamType(player)
    end)
end

--==================================================
-- PLAYER STATISTICS
--==================================================

local function getPlayerStatsByID(userId)
    userId = tonumber(userId)

    if not userId then
        warn("Invalid player UserId.")
        return nil
    end

    return safeCall(function()
        return FFAPI:GetPlayerStatsFromID(userId)
    end)
end

local function getPlayerStatsByName(username)
    return safeCall(function()
        return FFAPI:GetPlayerStatsFromName(username)
    end)
end

local function getOfflinePlayerStats(username)
    return safeCall(function()
        return FFAPI:GetOfflinePlayerStatsFromName(username)
    end)
end

local function updateTrackedPlayers()
    for _, userId in ipairs(SETTINGS.TrackedPlayers) do
        local stats = getPlayerStatsByID(userId)

        if stats then
            StreamerData.Players[tostring(userId)] = stats

            if SETTINGS.PrintPlayerStats then
                print("PLAYER STATS UPDATED:", userId)
            end
        end
    end
end

--==================================================
-- PLAYER STAT CATEGORY ACCESS
--==================================================

local function getPlayerCategory(userId, category)
    local playerStats = getPlayerStatsByID(userId)

    if not playerStats then
        return nil
    end

    return playerStats[string.lower(category)]
end

-- Available categories:
-- qb  = Quarterback
-- wr  = Wide Receiver
-- rb  = Running Back
-- db  = Defensive Back
-- def = Defense
-- k   = Kicking
-- other = Other information

local function getPlayerStat(userId, category, statName)
    local categoryStats = getPlayerCategory(userId, category)

    if not categoryStats then
        return nil
    end

    return categoryStats[statName]
end

--==================================================
-- PLAYER STAT EXAMPLES
--==================================================

local function getQuarterbackStats(userId)
    local stats = getPlayerCategory(userId, "qb")

    if not stats then return nil end

    return {
        Completions = stats.comp,
        Yards = stats.yds,
        Touchdowns = stats.td,
        Interceptions = stats.int,
        Incompletions = stats.inc,
        Sacks = stats.sack,
        LongestPass = stats.long,
        Average = stats.avg,
    }
end

local function getReceiverStats(userId)
    local stats = getPlayerCategory(userId, "wr")

    if not stats then return nil end

    return {
        Receptions = stats.catch,
        Yards = stats.yds,
        Touchdowns = stats.td,
        Targets = stats.tgt,
        YardsAfterCatch = stats.yac,
        LongestReception = stats.long,
    }
end

local function getRunningBackStats(userId)
    local stats = getPlayerCategory(userId, "rb")

    if not stats then return nil end

    return {
        Attempts = stats.att,
        Yards = stats.yds,
        Touchdowns = stats.td,
        LongestRun = stats.long,
        YardsPerAttempt = stats.ypa,
        TacklesBehindLine = stats.snk,
    }
end

local function getDefenseStats(userId)
    local stats = getPlayerCategory(userId, "def")

    if not stats then return nil end

    return {
        Tackles = stats.tack,
        Sacks = stats.sack,
        ForcedFumbles = stats.ffum,
        Interceptions = stats.int,
        Safeties = stats.safe,
        FumbleRecoveries = stats.rec,
        MissedTackles = stats.miss,
    }
end

local function getDefensiveBackStats(userId)
    local stats = getPlayerCategory(userId, "db")

    if not stats then return nil end

    return {
        Interceptions = stats.int,
        PassDeflections = stats.defl,
        Touchdowns = stats.td,
        Targets = stats.tgt,
        YardsAllowed = stats.yds_allow,
        CatchesAllowed = stats.catch_allow,
        TouchdownsAllowed = stats.td_allow,
    }
end

local function getKickingStats(userId)
    local stats = getPlayerCategory(userId, "k")

    if not stats then return nil end

    return {
        FieldGoalsMade = stats.good,
        FieldGoalAttempts = stats.att,
        FieldGoalPercentage = stats.avg,
        LongestFieldGoal = stats.long,
        PATsMade = stats.pat_good,
        PATAttempts = stats.pat_att,
        PATPercentage = stats.pat_avg,
    }
end

--==================================================
-- TEAM ENUMS
--==================================================

local TeamType = FFAPI.Enum.TeamType
local ScoreType = FFAPI.Enum.ScoreType

-- Example:
-- TeamType.Home
-- TeamType.Away
--
-- ScoreType.Touchdown
-- Other ScoreType values depend on the official enum.

--==================================================
-- CUSTOM TEAM STATUS
--==================================================

local function getCustomTeamStatus()
    return {
        Home = safeCall(function()
            return FFAPI:IsUsingCustomHomeTeam()
        end),

        Away = safeCall(function()
            return FFAPI:IsUsingCustomAwayTeam()
        end),
    }
end

--==================================================
-- LAST EVENT INFORMATION
--==================================================

local function updateLastEvents()
    StreamerData.LastEvents = FFAPI.LastEvents
end

--==================================================
-- EVENT LISTENERS
--==================================================

local function connectEvent(eventName, callback)
    local eventObject = FFAPI.Events[eventName]

    if eventObject and eventObject.Event then
        eventObject.Event:Connect(function(...)
            StreamerData.Events[eventName] = {
                Time = os.clock(),
                Arguments = {...},
            }

            if SETTINGS.PrintEvents then
                print("FUSION EVENT:", eventName, ...)
            end

            callback(...)
        end)
    else
        warn("Fusion event unavailable:", eventName)
    end
end

-- Score changes
connectEvent("HomeScored", function()
    updateGameValues()
end)

connectEvent("AwayScored", function()
    updateGameValues()
end)

-- Timeout changes
connectEvent("HomeTimeoutChange", function()
    updateGameValues()
end)

connectEvent("AwayTimeoutChange", function()
    updateGameValues()
end)

-- Clock changes
connectEvent("ClockTick", function()
    updateGameValues()
end)

connectEvent("PlayClockTick", function()
    updateGameValues()
end)

-- Quarter and status changes
connectEvent("QuarterChange", function()
    updateGameValues()
end)

connectEvent("StatusChange", function()
    updateGameValues()
end)

-- Scoring events
connectEvent("Touchdown", function() end)
connectEvent("FieldGoal", function() end)
connectEvent("ExtraPoint", function() end)
connectEvent("TwoPoint", function() end)
connectEvent("Safety", function() end)
connectEvent("KickMissed", function() end)

-- Ball events
connectEvent("BallThrown", function() end)

connectEvent("BallCaught", function(receiverId)
    StreamerData.Events.LastReceiverId = receiverId
end)

-- Play events
connectEvent("PrePlayEvent", function() end)
connectEvent("InPlayEvent", function() end)
connectEvent("AfterPlayEvent", function() end)

connectEvent("PlayFinishedEvent", function(playInfo)
    StreamerData.Events.LastPlayInformation = playInfo
end)

-- Player statistics
connectEvent("PlayerStatsUpdated", function(playerStats)
    StreamerData.Players = playerStats
end)

-- Game and team events
connectEvent("GameEndEvent", function(winningTeam)
    StreamerData.Events.WinningTeam = winningTeam
end)

connectEvent("TeamsChangedEvent", function()
    updateTeamInformation()
end)

--==================================================
-- PLAYER STAT COLLECTION
--==================================================

if not FFAPI:IsCollectingPlayerStats() then
    FFAPI:StartPlayerStatsCollection(SETTINGS.PlayerStatsRefreshRate)
end

--==================================================
-- INITIAL DATA COLLECTION
--==================================================

safeCall(function()
    FFAPI:RefreshPlayerStats()
end)

updateGameValues()
updateTeamInformation()
updateTrackedPlayers()
updateLastEvents()

--==================================================
-- AUTOMATIC DATA REFRESH
--==================================================

task.spawn(function()
    while true do
        updateGameValues()
        updateTeamInformation()
        updateTrackedPlayers()
        updateLastEvents()

        task.wait(1)
    end
end)

--==================================================
-- STREAMER ACCESS FUNCTIONS
--==================================================

_G.FusionStreamer = {
    Data = StreamerData,

    GetPlayerStatsByID = getPlayerStatsByID,
    GetPlayerStatsByName = getPlayerStatsByName,
    GetOfflinePlayerStats = getOfflinePlayerStats,

    GetPlayerCategory = getPlayerCategory,
    GetPlayerStat = getPlayerStat,

    GetQuarterbackStats = getQuarterbackStats,
    GetReceiverStats = getReceiverStats,
    GetRunningBackStats = getRunningBackStats,
    GetDefenseStats = getDefenseStats,
    GetDefensiveBackStats = getDefensiveBackStats,
    GetKickingStats = getKickingStats,

    GetTeamPlayers = getTeamPlayers,
    GetTeamQuarterbacks = getTeamQuarterbacks,
    GetPlayerTeam = getPlayerTeam,
    GetPlayerTeamType = getPlayerTeamType,

    GetCustomTeamStatus = getCustomTeamStatus,

    TeamType = TeamType,
    ScoreType = ScoreType,
}

print("========================================")
print("FUSION STREAMER API READY")
print("Game values loaded")
print("Team information loaded")
print("Player statistics collection started")
print("========================================")
