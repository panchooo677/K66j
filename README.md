-- ScriptBlox UI - Infinite Scroll Fixed (No Stuck)
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

if PlayerGui:FindFirstChild("ScriptBloxUI") then
    PlayerGui.ScriptBloxUI:Destroy()
end

local UITransparency = 0.3

local Colors = {
    Background = Color3.fromRGB(17, 17, 27),
    Secondary = Color3.fromRGB(24, 24, 37),
    Card = Color3.fromRGB(30, 30, 46),
    Primary = Color3.fromRGB(137, 180, 250),
    Green = Color3.fromRGB(166, 227, 161),
    Red = Color3.fromRGB(243, 139, 168),
    Yellow = Color3.fromRGB(249, 226, 175),
    Orange = Color3.fromRGB(250, 179, 135),
    Purple = Color3.fromRGB(203, 166, 247),
    Teal = Color3.fromRGB(148, 226, 213),
    Pink = Color3.fromRGB(245, 194, 231),
    Cyan = Color3.fromRGB(137, 220, 235),
    Text = Color3.fromRGB(205, 214, 244),
    SubText = Color3.fromRGB(147, 153, 178),
    Border = Color3.fromRGB(49, 50, 68),
    Dislike = Color3.fromRGB(150, 150, 150),
}

local State = {
    currentPage = 1,
    maxPerPage = 20,
    totalPages = 999,
    isLoading = false,
    hasMore = true,
    currentQuery = nil,
    currentMode = nil,
    currentGameId = nil,
    currentGameName = nil,
    isGameSearch = false,
    loadedScripts = {},
    currentScript = "",
    currentKeyLink = "",
    currentScriptUrl = "",
    currentSlug = "",
    totalLoaded = 0,
    seenIds = {},
    totalFromApi = 0,
    -- Game search specific
    gameStrategies = {},
    gameStratIdx = 1,
    gameStratPage = {},
    gameStratMaxPage = {},
    gameStratDone = {},
    emptyStreak = 0,
    retryCount = 0
}

local function FormatNumber(num)
    if not num or num == 0 then return "0" end
    if num >= 1000000 then return string.format("%.1fM", num / 1000000):gsub("%.0M", "M")
    elseif num >= 1000 then return string.format("%.1fK", num / 1000):gsub("%.0K", "K") end
    return tostring(num)
end

local function GetLikePercentage(likes, dislikes)
    local total = (likes or 0) + (dislikes or 0)
    if total == 0 then return 100 end
    return math.floor(((likes or 0) / total) * 100)
end

local function FormatTimeAgo(dateString)
    if not dateString then return "?" end
    local ok, result = pcall(function()
        local y, mo, d, h, mi, s = dateString:match("(%d+)-(%d+)-(%d+)T(%d+):(%d+):(%d+)")
        if not y then return "?" end
        local t = os.time({year=tonumber(y), month=tonumber(mo), day=tonumber(d), hour=tonumber(h), min=tonumber(mi), sec=tonumber(s)})
        local diff = os.time() - t
        if diff < 60 then return "now"
        elseif diff < 3600 then return math.floor(diff/60).."m"
        elseif diff < 86400 then return math.floor(diff/3600).."h"
        elseif diff < 604800 then return math.floor(diff/86400).."d"
        else return math.floor(diff/604800).."w" end
    end)
    return ok and result or "?"
end

local function GetScriptUrl(slug)
    return slug and slug ~= "" and ("https://scriptblox.com/script/"..slug) or ""
end

local function GetCurrentGameInfo()
    local gameId = game.PlaceId
    local universeId = game.GameId
    local gameName = "Unknown Game"
    pcall(function()
        local info = MarketplaceService:GetProductInfo(gameId)
        if info and info.Name then gameName = info.Name end
    end)
    return gameId, gameName, universeId
end

local function getScreenSize()
    local c = workspace.CurrentCamera
    return c and c.ViewportSize or Vector2.new(1920, 1080)
end

local function isInMobileControlZone(pos)
    local s = getScreenSize()
    return (pos.X < s.X * 0.4 and pos.Y > s.Y * 0.5) or (pos.X > s.X * 0.65 and pos.Y > s.Y * 0.6)
end

local function HttpRequest(url)
    local ok, res = pcall(function()
        local r
        if syn and syn.request then r = syn.request({Url=url, Method="GET"})
        elseif http_request then r = http_request({Url=url, Method="GET"})
        elseif request then r = request({Url=url, Method="GET"})
        elseif http and http.request then r = http.request({Url=url, Method="GET"}) end
        if r then
            local body = r.Body or r.body
            if body then return HttpService:JSONDecode(body) end
        end
        return nil
    end)
    return ok and res or nil
end

local function CopyToClipboard(text)
    pcall(function()
        if setclipboard then setclipboard(text)
        elseif toclipboard then toclipboard(text)
        elseif Clipboard and Clipboard.set then Clipboard.set(text) end
    end)
end

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ScriptBloxUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 5
ScreenGui.Parent = PlayerGui

local MainFrame = Instance.new("Frame")
MainFrame.Name = "Main"
MainFrame.Size = UDim2.new(0, 520, 0, 420)
MainFrame.Position = UDim2.new(0.5, -260, 0.5, -210)
MainFrame.BackgroundColor3 = Colors.Background
MainFrame.BackgroundTransparency = UITransparency
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", MainFrame).Color = Colors.Border

local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Name = "Toggle"
ToggleBtn.Size = UDim2.new(0, 60, 0, 60)
ToggleBtn.Position = UDim2.new(1, -80, 0.5, -30)
ToggleBtn.BackgroundColor3 = Colors.Primary
ToggleBtn.Text = "📜"
ToggleBtn.TextSize = 28
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextColor3 = Colors.Background
ToggleBtn.Visible = false
ToggleBtn.ZIndex = 100
ToggleBtn.Parent = ScreenGui
Instance.new("UICorner", ToggleBtn).CornerRadius = UDim.new(0, 15)
Instance.new("UIStroke", ToggleBtn).Color = Colors.Text

local tDrag, tStart, tPos = false, nil, nil
ToggleBtn.InputBegan:Connect(function(i)
    if (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) and not isInMobileControlZone(i.Position) then
        tDrag = true; tStart = Vector2.new(i.Position.X, i.Position.Y); tPos = ToggleBtn.Position
    end
end)
ToggleBtn.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        if tDrag and (Vector2.new(i.Position.X, i.Position.Y) - tStart).Magnitude < 10 then
            MainFrame.Visible = true; ToggleBtn.Visible = false
        end; tDrag = false
    end
end)

local hDrag, hStart, hPos = false, nil, nil
UserInputService.InputChanged:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
        if isInMobileControlZone(i.Position) then return end
        if tDrag and tStart then
            local d = Vector2.new(i.Position.X, i.Position.Y) - tStart
            ToggleBtn.Position = UDim2.new(tPos.X.Scale, tPos.X.Offset + d.X, tPos.Y.Scale, tPos.Y.Offset + d.Y)
        end
        if hDrag and hStart then
            local d = Vector2.new(i.Position.X, i.Position.Y) - hStart
            MainFrame.Position = UDim2.new(hPos.X.Scale, hPos.X.Offset + d.X, hPos.Y.Scale, hPos.Y.Offset + d.Y)
        end
    end
end)

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 45)
Header.BackgroundColor3 = Colors.Secondary
Header.BackgroundTransparency = UITransparency
Header.Parent = MainFrame
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 8)

Header.InputBegan:Connect(function(i)
    if (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) and not isInMobileControlZone(i.Position) then
        hDrag = true; hStart = Vector2.new(i.Position.X, i.Position.Y); hPos = MainFrame.Position
    end
end)
Header.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then hDrag = false end
end)

local Logo = Instance.new("TextLabel")
Logo.Size = UDim2.new(0, 100, 0, 45)
Logo.Position = UDim2.new(0, 10, 0, 0)
Logo.BackgroundTransparency = 1
Logo.Text = "📜 ScriptBlox"
Logo.TextColor3 = Colors.Text
Logo.TextSize = 14
Logo.Font = Enum.Font.GothamBold
Logo.TextXAlignment = Enum.TextXAlignment.Left
Logo.Parent = Header

local SearchFrame = Instance.new("Frame")
SearchFrame.Size = UDim2.new(0, 200, 0, 28)
SearchFrame.Position = UDim2.new(0, 115, 0.5, -14)
SearchFrame.BackgroundColor3 = Colors.Background
SearchFrame.BackgroundTransparency = UITransparency
SearchFrame.Parent = Header
Instance.new("UICorner", SearchFrame).CornerRadius = UDim.new(0, 6)

local SearchBox = Instance.new("TextBox")
SearchBox.Size = UDim2.new(1, -35, 1, 0)
SearchBox.Position = UDim2.new(0, 8, 0, 0)
SearchBox.BackgroundTransparency = 1
SearchBox.PlaceholderText = ""
SearchBox.TextColor3 = Colors.Text
SearchBox.TextSize = 11
SearchBox.Font = Enum.Font.Gotham
SearchBox.TextXAlignment = Enum.TextXAlignment.Left
SearchBox.ClearTextOnFocus = false
SearchBox.Text = ""
SearchBox.Parent = SearchFrame

local SearchBtn = Instance.new("TextButton")
SearchBtn.Size = UDim2.new(0, 28, 1, 0)
SearchBtn.Position = UDim2.new(1, -28, 0, 0)
SearchBtn.BackgroundColor3 = Colors.Primary
SearchBtn.Text = "→"
SearchBtn.TextColor3 = Colors.Background
SearchBtn.TextSize = 14
SearchBtn.Font = Enum.Font.GothamBold
SearchBtn.Parent = SearchFrame
Instance.new("UICorner", SearchBtn).CornerRadius = UDim.new(0, 6)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 24, 0, 24)
CloseBtn.Position = UDim2.new(1, -32, 0.5, -12)
CloseBtn.BackgroundColor3 = Colors.Red
CloseBtn.Text = "×"
CloseBtn.TextColor3 = Colors.Text
CloseBtn.TextSize = 16
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = Header
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(1, 0)
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 24, 0, 24)
MinBtn.Position = UDim2.new(1, -60, 0.5, -12)
MinBtn.BackgroundColor3 = Colors.Yellow
MinBtn.Text = "-"
MinBtn.TextColor3 = Colors.Background
MinBtn.TextSize = 18
MinBtn.Font = Enum.Font.GothamBold
MinBtn.Parent = Header
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(1, 0)
MinBtn.MouseButton1Click:Connect(function() MainFrame.Visible = false; ToggleBtn.Visible = true end)

local TabBar = Instance.new("Frame")
TabBar.Size = UDim2.new(1, 0, 0, 32)
TabBar.Position = UDim2.new(0, 0, 0, 45)
TabBar.BackgroundColor3 = Colors.Secondary
TabBar.BackgroundTransparency = UITransparency
TabBar.Parent = MainFrame

local TL = Instance.new("UIListLayout", TabBar)
TL.FillDirection = Enum.FillDirection.Horizontal
TL.Padding = UDim.new(0, 6)
TL.VerticalAlignment = Enum.VerticalAlignment.Center
Instance.new("UIPadding", TabBar).PaddingLeft = UDim.new(0, 8)

local function MakeTab(txt, col, par)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0, #txt * 6 + 20, 0, 22)
    b.BackgroundColor3 = col; b.Text = txt; b.TextColor3 = Colors.Background
    b.TextSize = 10; b.Font = Enum.Font.GothamBold; b.Parent = par
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
    return b
end

local FreeTab = MakeTab("✨ Free", Colors.Green, TabBar)
local ThisGameTab = MakeTab("🎯 This Game", Colors.Cyan, TabBar)
local RefreshTab = MakeTab("🔄 Refresh", Colors.Orange, TabBar)

local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(0, 180, 0, 22)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = ""
StatusLabel.TextColor3 = Colors.SubText
StatusLabel.TextSize = 9
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left
StatusLabel.Parent = TabBar

local GameInfoBar = Instance.new("Frame")
GameInfoBar.Size = UDim2.new(1, 0, 0, 20)
GameInfoBar.Position = UDim2.new(0, 0, 0, 77)
GameInfoBar.BackgroundColor3 = Colors.Cyan
GameInfoBar.BackgroundTransparency = 0.85
GameInfoBar.Parent = MainFrame

local GameInfoLabel = Instance.new("TextLabel")
GameInfoLabel.Size = UDim2.new(1, -16, 1, 0)
GameInfoLabel.Position = UDim2.new(0, 8, 0, 0)
GameInfoLabel.BackgroundTransparency = 1
GameInfoLabel.Text = "🎮 Loading..."
GameInfoLabel.TextColor3 = Colors.Cyan
GameInfoLabel.TextSize = 9
GameInfoLabel.Font = Enum.Font.GothamMedium
GameInfoLabel.TextXAlignment = Enum.TextXAlignment.Left
GameInfoLabel.TextTruncate = Enum.TextTruncate.AtEnd
GameInfoLabel.Parent = GameInfoBar

local CopyIdBtn = Instance.new("TextButton")
CopyIdBtn.Size = UDim2.new(0, 55, 0, 16)
CopyIdBtn.Position = UDim2.new(1, -115, 0, 2)
CopyIdBtn.BackgroundColor3 = Colors.Primary
CopyIdBtn.BackgroundTransparency = 0.3
CopyIdBtn.Text = "📋 ID"
CopyIdBtn.TextColor3 = Colors.Text
CopyIdBtn.TextSize = 8
CopyIdBtn.Font = Enum.Font.GothamBold
CopyIdBtn.Visible = false
CopyIdBtn.Parent = GameInfoBar
Instance.new("UICorner", CopyIdBtn).CornerRadius = UDim.new(0, 4)

local CopyNameBtn = Instance.new("TextButton")
CopyNameBtn.Size = UDim2.new(0, 55, 0, 16)
CopyNameBtn.Position = UDim2.new(1, -57, 0, 2)
CopyNameBtn.BackgroundColor3 = Colors.Purple
CopyNameBtn.BackgroundTransparency = 0.3
CopyNameBtn.Text = "📋 Name"
CopyNameBtn.TextColor3 = Colors.Text
CopyNameBtn.TextSize = 8
CopyNameBtn.Font = Enum.Font.GothamBold
CopyNameBtn.Visible = false
CopyNameBtn.Parent = GameInfoBar
Instance.new("UICorner", CopyNameBtn).CornerRadius = UDim.new(0, 4)

local CurrentGameId, CurrentGameName, CurrentUniverseId = 0, "", 0
task.spawn(function()
    CurrentGameId, CurrentGameName, CurrentUniverseId = GetCurrentGameInfo()
    GameInfoLabel.Text = "🎮 " .. CurrentGameName .. " (ID: " .. CurrentGameId .. ")"
end)

CopyIdBtn.MouseButton1Click:Connect(function()
    CopyToClipboard(tostring(CurrentGameId))
    CopyIdBtn.Text = "✓ Done"; task.delay(1, function() CopyIdBtn.Text = "📋 ID" end)
end)
CopyNameBtn.MouseButton1Click:Connect(function()
    CopyToClipboard(CurrentGameName)
    CopyNameBtn.Text = "✓ Done"; task.delay(1, function() CopyNameBtn.Text = "📋 Name" end)
end)

local function SetCopyVisible(v)
    CopyIdBtn.Visible = v; CopyNameBtn.Visible = v
    GameInfoLabel.Size = v and UDim2.new(1, -120, 1, 0) or UDim2.new(1, -16, 1, 0)
end

local Content = Instance.new("ScrollingFrame")
Content.Size = UDim2.new(1, -16, 1, -105)
Content.Position = UDim2.new(0, 8, 0, 100)
Content.BackgroundTransparency = 1
Content.ScrollBarThickness = 4
Content.ScrollBarImageColor3 = Colors.Primary
Content.CanvasSize = UDim2.new(0, 0, 0, 0)
Content.Parent = MainFrame

local Grid = Instance.new("UIGridLayout", Content)
Grid.CellSize = UDim2.new(0, 160, 0, 175)
Grid.CellPadding = UDim2.new(0, 6, 0, 6)
Grid.SortOrder = Enum.SortOrder.LayoutOrder

local LoadingFrame = Instance.new("Frame")
LoadingFrame.Size = UDim2.new(1, 0, 1, 0)
LoadingFrame.BackgroundColor3 = Colors.Background
LoadingFrame.BackgroundTransparency = 0.5
LoadingFrame.Visible = false
LoadingFrame.ZIndex = 50
LoadingFrame.Parent = MainFrame

local LoadingText = Instance.new("TextLabel")
LoadingText.Size = UDim2.new(1, 0, 1, 0)
LoadingText.BackgroundTransparency = 1
LoadingText.Text = "🔄 Loading..."
LoadingText.TextColor3 = Colors.Primary
LoadingText.TextSize = 18
LoadingText.Font = Enum.Font.GothamBold
LoadingText.ZIndex = 51
LoadingText.Parent = LoadingFrame

-- Modal
local ModalOverlay = Instance.new("Frame")
ModalOverlay.Size = UDim2.new(1, 0, 1, 0)
ModalOverlay.BackgroundColor3 = Color3.new(0, 0, 0)
ModalOverlay.BackgroundTransparency = 0.5
ModalOverlay.Visible = false
ModalOverlay.ZIndex = 60
ModalOverlay.Parent = MainFrame

local Modal = Instance.new("Frame")
Modal.Size = UDim2.new(0, 440, 0, 340)
Modal.Position = UDim2.new(0.5, -220, 0.5, -170)
Modal.BackgroundColor3 = Colors.Card
Modal.BackgroundTransparency = UITransparency
Modal.ZIndex = 61
Modal.Parent = ModalOverlay
Instance.new("UICorner", Modal).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", Modal).Color = Colors.Border

local MH = Instance.new("Frame")
MH.Size = UDim2.new(1, 0, 0, 35)
MH.BackgroundColor3 = Colors.Secondary
MH.BackgroundTransparency = UITransparency
MH.ZIndex = 62; MH.Parent = Modal
Instance.new("UICorner", MH).CornerRadius = UDim.new(0, 8)

local MT = Instance.new("TextLabel")
MT.Size = UDim2.new(1, -50, 1, 0)
MT.Position = UDim2.new(0, 10, 0, 0)
MT.BackgroundTransparency = 1
MT.Text = "📜 Script Viewer"
MT.TextColor3 = Colors.Text
MT.TextSize = 12
MT.Font = Enum.Font.GothamBold
MT.TextXAlignment = Enum.TextXAlignment.Left
MT.TextTruncate = Enum.TextTruncate.AtEnd
MT.ZIndex = 62; MT.Parent = MH

local MC = Instance.new("TextButton")
MC.Size = UDim2.new(0, 25, 0, 25)
MC.Position = UDim2.new(1, -30, 0.5, -12)
MC.BackgroundColor3 = Colors.Red
MC.Text = "×"; MC.TextColor3 = Colors.Text
MC.TextSize = 14; MC.Font = Enum.Font.GothamBold
MC.ZIndex = 63; MC.Parent = MH
Instance.new("UICorner", MC).CornerRadius = UDim.new(0, 6)
MC.MouseButton1Click:Connect(function() ModalOverlay.Visible = false end)

local MI = Instance.new("Frame")
MI.Size = UDim2.new(1, -16, 0, 20)
MI.Position = UDim2.new(0, 8, 0, 40)
MI.BackgroundTransparency = 1; MI.ZIndex = 62; MI.Parent = Modal

local GB = Instance.new("TextLabel")
GB.Size = UDim2.new(0, 120, 0, 16)
GB.BackgroundColor3 = Colors.Primary; GB.BackgroundTransparency = 0.7
GB.Text = "🎮 Game"; GB.TextColor3 = Colors.Primary
GB.TextSize = 8; GB.Font = Enum.Font.GothamMedium
GB.TextTruncate = Enum.TextTruncate.AtEnd; GB.ZIndex = 62; GB.Parent = MI
Instance.new("UICorner", GB).CornerRadius = UDim.new(0, 4)

local SB = Instance.new("TextLabel")
SB.Size = UDim2.new(0, 55, 0, 16)
SB.Position = UDim2.new(0, 125, 0, 0)
SB.BackgroundColor3 = Colors.Green
SB.Text = "✓ Working"; SB.TextColor3 = Colors.Background
SB.TextSize = 7; SB.Font = Enum.Font.GothamBold; SB.ZIndex = 62; SB.Parent = MI
Instance.new("UICorner", SB).CornerRadius = UDim.new(0, 4)

local ML = Instance.new("TextLabel")
ML.Size = UDim2.new(0, 120, 0, 16)
ML.Position = UDim2.new(0, 185, 0, 0)
ML.BackgroundTransparency = 1
ML.Text = "❤️ 0 | 👎 0"; ML.TextColor3 = Colors.SubText
ML.TextSize = 9; ML.Font = Enum.Font.GothamMedium
ML.TextXAlignment = Enum.TextXAlignment.Left; ML.ZIndex = 62; ML.Parent = MI

local SS = Instance.new("ScrollingFrame")
SS.Size = UDim2.new(1, -16, 1, -130)
SS.Position = UDim2.new(0, 8, 0, 65)
SS.BackgroundColor3 = Colors.Background
SS.BackgroundTransparency = UITransparency
SS.ScrollBarThickness = 4; SS.ScrollBarImageColor3 = Colors.Primary
SS.CanvasSize = UDim2.new(0, 0, 0, 0)
SS.AutomaticCanvasSize = Enum.AutomaticSize.Y
SS.ZIndex = 62; SS.Parent = Modal
Instance.new("UICorner", SS).CornerRadius = UDim.new(0, 6)

local SC = Instance.new("TextLabel")
SC.Size = UDim2.new(1, -10, 0, 0)
SC.Position = UDim2.new(0, 5, 0, 5)
SC.BackgroundTransparency = 1; SC.Text = ""
SC.TextColor3 = Colors.Green; SC.TextSize = 9; SC.Font = Enum.Font.Code
SC.TextXAlignment = Enum.TextXAlignment.Left; SC.TextYAlignment = Enum.TextYAlignment.Top
SC.TextWrapped = true; SC.AutomaticSize = Enum.AutomaticSize.Y
SC.ZIndex = 62; SC.Parent = SS

local MBF = Instance.new("Frame")
MBF.Size = UDim2.new(1, -16, 0, 50)
MBF.Position = UDim2.new(0, 8, 1, -58)
MBF.BackgroundTransparency = 1; MBF.ZIndex = 62; MBF.Parent = Modal

local function MakeModalBtn(txt, col, pos)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0.32, -2, 0, 22); b.Position = pos
    b.BackgroundColor3 = col; b.Text = txt; b.TextColor3 = Colors.Background
    b.TextSize = 10; b.Font = Enum.Font.GothamBold; b.ZIndex = 63; b.Parent = MBF
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
    return b
end

local CopyBtn = MakeModalBtn("📋 Copy", Colors.Secondary, UDim2.new(0,0,0,0))
CopyBtn.TextColor3 = Colors.Text
local ExecBtn = MakeModalBtn("▶ Execute", Colors.Primary, UDim2.new(0.33,0,0,0))
local UrlBtn = MakeModalBtn("🔗 URL", Colors.Pink, UDim2.new(0.66,0,0,0))

CopyBtn.MouseButton1Click:Connect(function()
    CopyToClipboard(State.currentScript)
    CopyBtn.Text = "✓ Copied!"; task.delay(1, function() CopyBtn.Text = "📋 Copy" end)
end)
ExecBtn.MouseButton1Click:Connect(function()
    ExecBtn.Text = "⏳..."
    task.spawn(function()
        local ok = pcall(function() loadstring(State.currentScript)() end)
        ExecBtn.Text = ok and "✓ Done!" or "✕ Error"
        task.delay(1, function() ExecBtn.Text = "▶ Execute" end)
    end)
end)
UrlBtn.MouseButton1Click:Connect(function()
    if State.currentScriptUrl ~= "" then
        CopyToClipboard(State.currentScriptUrl)
        UrlBtn.Text = "✓"; task.delay(1, function() UrlBtn.Text = "🔗 URL" end)
    end
end)

-- Core
local function UpdateCanvas()
    task.defer(function()
        Content.CanvasSize = UDim2.new(0, 0, 0, Grid.AbsoluteContentSize.Y + 20)
    end)
end

local function ClearContent()
    for _, c in pairs(Content:GetChildren()) do
        if c:IsA("Frame") then c:Destroy() end
    end
    State.totalLoaded = 0; State.loadedScripts = {}
end

local function FullReset()
    State.currentPage = 1; State.isLoading = false; State.hasMore = true
    State.totalPages = 999; State.currentGameId = nil; State.currentGameName = nil
    State.isGameSearch = false; State.currentQuery = nil; State.currentMode = nil
    State.seenIds = {}; State.totalFromApi = 0
    State.gameStrategies = {}; State.gameStratIdx = 1
    State.gameStratPage = {}; State.gameStratMaxPage = {}; State.gameStratDone = {}
    State.emptyStreak = 0; State.retryCount = 0
end

local function CreateCard(data, index)
    local id = data._id or data.slug or tostring(index)..tostring(tick())
    if State.loadedScripts[id] then return false end
    State.loadedScripts[id] = true
    State.totalLoaded = State.totalLoaded + 1

    local hasKey = data.key or data.keySystem or data.hasKey or false
    local keyLink = data.keyLink or data.key_link or ""
    local slug = data.slug or ""
    local scriptUrl = GetScriptUrl(slug)
    local likes = data.likes or data.likeCount or 0
    local dislikes = data.dislikes or data.dislikeCount or 0
    local views = data.views or 0
    local lp = GetLikePercentage(likes, dislikes)

    local gid, gname = nil, "Universal"
    if data.game then
        gid = data.game.gameId or data.game.placeId or data.game.id
        gname = data.game.name or "Unknown"
    end

    local ut = FormatTimeAgo(data.createdAt or data.updatedAt)
    local imgUrl = data.game and data.game.imageUrl and ("https://scriptblox.com"..data.game.imageUrl) or nil
    local isCur = gid and tonumber(gid) == tonumber(CurrentGameId)

    local card = Instance.new("Frame")
    card.Name = "C"..State.totalLoaded
    card.BackgroundColor3 = Colors.Card; card.BackgroundTransparency = UITransparency
    card.LayoutOrder = State.totalLoaded; card.Parent = Content
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 6)
    local cs = Instance.new("UIStroke", card)
    cs.Color = isCur and Colors.Cyan or Colors.Border
    cs.Transparency = UITransparency; cs.Thickness = isCur and 2 or 1

    local ia = Instance.new("Frame")
    ia.Size = UDim2.new(1, 0, 0, 50); ia.BackgroundColor3 = Colors.Secondary
    ia.ClipsDescendants = true; ia.Parent = card
    Instance.new("UICorner", ia).CornerRadius = UDim.new(0, 6)

    local gi = Instance.new("ImageLabel")
    gi.Size = UDim2.new(1, 0, 1, 0); gi.BackgroundTransparency = 1
    gi.ScaleType = Enum.ScaleType.Crop; gi.Parent = ia

    local fb = Instance.new("TextLabel")
    fb.Size = UDim2.new(1, 0, 1, 0); fb.BackgroundTransparency = 1
    fb.Text = "🎮"; fb.TextSize = 22; fb.Parent = ia

    task.spawn(function()
        if imgUrl then pcall(function() gi.Image = imgUrl; task.wait(0.3); if gi.Image ~= "" then fb.Visible = false end end) end
        if fb.Visible and gid then pcall(function() gi.Image = "rbxthumb://type=GameIcon&id="..tostring(gid).."&w=150&h=150"; task.wait(0.3); if gi.Image ~= "" then fb.Visible = false end end) end
    end)

    local st = Instance.new("TextLabel")
    st.Size = UDim2.new(0, 42, 0, 12); st.Position = UDim2.new(0, 3, 0, 3)
    st.BackgroundColor3 = data.isPatched and Colors.Red or Colors.Green; st.BackgroundTransparency = 0.15
    st.Text = data.isPatched and "Patched" or "Working"; st.TextColor3 = Colors.Text
    st.TextSize = 7; st.Font = Enum.Font.GothamBold; st.ZIndex = 2; st.Parent = ia
    Instance.new("UICorner", st).CornerRadius = UDim.new(0, 3)

    local kb = Instance.new("TextLabel")
    kb.Size = UDim2.new(0, 35, 0, 12); kb.Position = UDim2.new(1, -38, 0, 3)
    kb.BackgroundColor3 = hasKey and Colors.Orange or Colors.Purple; kb.BackgroundTransparency = 0.15
    kb.Text = hasKey and "🔑Key" or "🔓Free"; kb.TextColor3 = Colors.Text
    kb.TextSize = 6; kb.Font = Enum.Font.GothamBold; kb.ZIndex = 2; kb.Parent = ia
    Instance.new("UICorner", kb).CornerRadius = UDim.new(0, 3)

    if isCur and State.isGameSearch then
        local tb = Instance.new("TextLabel")
        tb.Size = UDim2.new(0, 50, 0, 12); tb.Position = UDim2.new(0, 3, 1, -15)
        tb.BackgroundColor3 = Colors.Cyan; tb.BackgroundTransparency = 0.15
        tb.Text = "✓ Match"; tb.TextColor3 = Colors.Background
        tb.TextSize = 7; tb.Font = Enum.Font.GothamBold; tb.ZIndex = 2; tb.Parent = ia
        Instance.new("UICorner", tb).CornerRadius = UDim.new(0, 3)
    end

    local tl = Instance.new("TextLabel")
    tl.Size = UDim2.new(1, -6, 0, 14); tl.Position = UDim2.new(0, 3, 0, 52)
    tl.BackgroundTransparency = 1; tl.Text = data.title or "Unknown"
    tl.TextColor3 = Colors.Text; tl.TextSize = 9; tl.Font = Enum.Font.GothamBold
    tl.TextXAlignment = Enum.TextXAlignment.Left; tl.TextTruncate = Enum.TextTruncate.AtEnd; tl.Parent = card

    local gl = Instance.new("TextLabel")
    gl.Size = UDim2.new(1, -6, 0, 11); gl.Position = UDim2.new(0, 3, 0, 66)
    gl.BackgroundTransparency = 1; gl.Text = "🎮 "..gname
    gl.TextColor3 = isCur and Colors.Cyan or Colors.SubText
    gl.TextSize = 7; gl.Font = Enum.Font.Gotham
    gl.TextXAlignment = Enum.TextXAlignment.Left; gl.TextTruncate = Enum.TextTruncate.AtEnd; gl.Parent = card

    local sr = Instance.new("Frame")
    sr.Size = UDim2.new(1, -6, 0, 14); sr.Position = UDim2.new(0, 3, 0, 78)
    sr.BackgroundTransparency = 1; sr.Parent = card

    local lt = Instance.new("TextLabel")
    lt.Size = UDim2.new(1, 0, 1, 0); lt.BackgroundTransparency = 1
    lt.Text = string.format("❤️%s  👎%s  👁%s", FormatNumber(likes), FormatNumber(dislikes), FormatNumber(views))
    lt.TextColor3 = Colors.SubText; lt.TextSize = 7; lt.Font = Enum.Font.Gotham
    lt.TextXAlignment = Enum.TextXAlignment.Left; lt.Parent = sr

    local lbg = Instance.new("Frame")
    lbg.Size = UDim2.new(1, -6, 0, 4); lbg.Position = UDim2.new(0, 3, 0, 94)
    lbg.BackgroundColor3 = Colors.Dislike; lbg.BackgroundTransparency = 0.5; lbg.Parent = card
    Instance.new("UICorner", lbg).CornerRadius = UDim.new(1, 0)

    local lf = Instance.new("Frame")
    lf.Size = UDim2.new(lp / 100, 0, 1, 0)
    lf.BackgroundColor3 = lp >= 50 and Colors.Green or Colors.Red; lf.Parent = lbg
    Instance.new("UICorner", lf).CornerRadius = UDim.new(1, 0)

    local tml = Instance.new("TextLabel")
    tml.Size = UDim2.new(1, -6, 0, 12); tml.Position = UDim2.new(0, 3, 0, 100)
    tml.BackgroundTransparency = 1; tml.Text = "🕐 "..ut.." | "..lp.."% 👍"
    tml.TextColor3 = Colors.Teal; tml.TextSize = 7; tml.Font = Enum.Font.Gotham
    tml.TextXAlignment = Enum.TextXAlignment.Left; tml.Parent = card

    local vb = Instance.new("TextButton")
    vb.Size = UDim2.new(0.48, -2, 0, 20); vb.Position = UDim2.new(0, 3, 0, 115)
    vb.BackgroundColor3 = Colors.Secondary; vb.Text = "👁 View"; vb.TextColor3 = Colors.Text
    vb.TextSize = 8; vb.Font = Enum.Font.GothamMedium; vb.Parent = card
    Instance.new("UICorner", vb).CornerRadius = UDim.new(0, 5)

    local rb = Instance.new("TextButton")
    rb.Size = UDim2.new(0.48, -2, 0, 20); rb.Position = UDim2.new(0.5, 1, 0, 115)
    rb.BackgroundColor3 = hasKey and Colors.Orange or Colors.Primary
    rb.Text = hasKey and "🔑 Run" or "▶ Run"; rb.TextColor3 = Colors.Background
    rb.TextSize = 8; rb.Font = Enum.Font.GothamBold; rb.Parent = card
    Instance.new("UICorner", rb).CornerRadius = UDim.new(0, 5)

    local cb = Instance.new("TextButton")
    cb.Size = UDim2.new(1, -6, 0, 18); cb.Position = UDim2.new(0, 3, 0, 138)
    cb.BackgroundColor3 = Colors.Pink; cb.Text = "🔗 Copy URL"; cb.TextColor3 = Colors.Background
    cb.TextSize = 8; cb.Font = Enum.Font.GothamBold; cb.Parent = card
    Instance.new("UICorner", cb).CornerRadius = UDim.new(0, 5)

    card.MouseEnter:Connect(function() TweenService:Create(cs, TweenInfo.new(0.15), {Color = Colors.Primary}):Play() end)
    card.MouseLeave:Connect(function() TweenService:Create(cs, TweenInfo.new(0.15), {Color = isCur and Colors.Cyan or Colors.Border}):Play() end)

    vb.MouseButton1Click:Connect(function()
        State.currentScript = data.script or "-- No script"
        State.currentKeyLink = keyLink; State.currentScriptUrl = scriptUrl; State.currentSlug = slug
        MT.Text = "📜 "..(data.title or "Script")
        GB.Text = "🎮 "..gname
        SB.Text = data.isPatched and "✕ Patched" or "✓ Working"
        SB.BackgroundColor3 = data.isPatched and Colors.Red or Colors.Green
        ML.Text = string.format("❤️ %s | 👎 %s | %d%%", FormatNumber(likes), FormatNumber(dislikes), lp)
        SC.Text = State.currentScript; ModalOverlay.Visible = true
    end)

    rb.MouseButton1Click:Connect(function()
        local s = data.script or ""
        if s ~= "" then
            rb.Text = "⏳..."
            task.spawn(function()
                local ok = pcall(function() loadstring(s)() end)
                rb.Text = ok and "✓" or "✕"
                task.delay(1, function() rb.Text = hasKey and "🔑 Run" or "▶ Run" end)
            end)
        end
    end)

    cb.MouseButton1Click:Connect(function()
        if scriptUrl ~= "" then
            CopyToClipboard(scriptUrl)
            cb.Text = "✓ Copied!"; task.delay(1, function() cb.Text = "🔗 Copy URL" end)
        end
    end)

    return true
end

-- =============================================
-- LOADING SYSTEM - NEVER GETS STUCK
-- =============================================

local function LoadNextSearchPage()
    if State.isLoading or not State.hasMore then return end
    State.isLoading = true

    task.spawn(function()
        local url
        if State.currentMode then
            url = string.format("https://scriptblox.com/api/script/fetch?page=%d&max=%d&mode=%s",
                State.currentPage, State.maxPerPage, State.currentMode)
        elseif State.currentQuery and State.currentQuery ~= "" then
            url = string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=%d",
                HttpService:UrlEncode(State.currentQuery), State.currentPage, State.maxPerPage)
        else
            State.isLoading = false; State.hasMore = false; return
        end

        local result = HttpRequest(url)

        if result and result.result then
            local scripts = result.result.scripts or {}
            State.totalPages = result.result.totalPages or 1
            State.totalFromApi = result.result.total or State.totalFromApi

            if #scripts > 0 then
                for _, d in ipairs(scripts) do
                    local uid = d._id or d.slug or ""
                    if uid ~= "" and not State.seenIds[uid] then
                        State.seenIds[uid] = true
                        CreateCard(d, State.totalLoaded + 1)
                    end
                end
                State.currentPage = State.currentPage + 1
                State.hasMore = State.currentPage <= State.totalPages
                State.retryCount = 0
                StatusLabel.Text = string.format("📊 %d / %s loaded",
                    State.totalLoaded, FormatNumber(State.totalFromApi))
            else
                State.hasMore = false
                StatusLabel.Text = string.format("📊 %d scripts (all loaded)", State.totalLoaded)
            end
            UpdateCanvas()
        else
            State.retryCount = State.retryCount + 1
            if State.retryCount >= 3 then
                -- Skip this page, try next
                State.currentPage = State.currentPage + 1
                State.retryCount = 0
                if State.currentPage > State.totalPages then
                    State.hasMore = false
                end
            end
        end

        State.isLoading = false
    end)
end

-- Game search: find next strategy that isn't done
local function FindNextActiveStrategy()
    local startIdx = State.gameStratIdx
    local totalStrats = #State.gameStrategies

    if totalStrats == 0 then return false end

    for i = 0, totalStrats - 1 do
        local idx = ((startIdx - 1 + i) % totalStrats) + 1
        if not State.gameStratDone[idx] then
            State.gameStratIdx = idx
            return true
        end
    end

    return false
end

local function LoadNextGamePage()
    if State.isLoading or not State.hasMore then return end

    -- Find a strategy that still has pages
    if not FindNextActiveStrategy() then
        State.hasMore = false
        StatusLabel.Text = string.format("🎯 %d scripts found (all loaded)", State.totalLoaded)
        return
    end

    State.isLoading = true

    task.spawn(function()
        local idx = State.gameStratIdx
        local strat = State.gameStrategies[idx]
        local page = State.gameStratPage[idx] or 1
        local gameId = State.currentGameId

        local url = strat.buildUrl(page)
        local result = HttpRequest(url)

        if result and result.result and result.result.scripts then
            local scripts = result.result.scripts or {}
            local apiPages = result.result.totalPages or 1

            -- Update max pages from API
            State.gameStratMaxPage[idx] = math.min(State.gameStratMaxPage[idx] or 999, apiPages)

            if #scripts == 0 then
                -- This strategy is exhausted
                State.gameStratDone[idx] = true
            else
                local addedCount = 0

                for _, sd in ipairs(scripts) do
                    local shouldAdd = false

                    if strat.filterById then
                        if sd.game then
                            local sid = sd.game.gameId or sd.game.placeId or sd.game.id
                            if sid and tonumber(sid) == tonumber(gameId) then
                                shouldAdd = true
                            end
                        end
                    else
                        shouldAdd = true
                    end

                    if shouldAdd then
                        local uid = sd._id or sd.slug or ""
                        if uid ~= "" and not State.seenIds[uid] then
                            State.seenIds[uid] = true
                            if CreateCard(sd, State.totalLoaded + 1) then
                                addedCount = addedCount + 1
                            end
                        end
                    end
                end

                -- Advance page
                State.gameStratPage[idx] = page + 1

                -- Check if this strategy is done
                if State.gameStratPage[idx] > (State.gameStratMaxPage[idx] or 999) then
                    State.gameStratDone[idx] = true
                end

                -- Track empty results to avoid infinite loops
                if addedCount == 0 then
                    State.emptyStreak = State.emptyStreak + 1
                    -- If 10 consecutive pages with no new results, mark strategy done
                    if State.emptyStreak >= 10 then
                        State.gameStratDone[idx] = true
                        State.emptyStreak = 0
                    end
                else
                    State.emptyStreak = 0
                end
            end

            -- Move to next strategy for round-robin
            State.gameStratIdx = (idx % #State.gameStrategies) + 1

            StatusLabel.Text = string.format("🎯 %d scripts found%s",
                State.totalLoaded,
                FindNextActiveStrategy() and " (scroll for more)" or " (all loaded)")
            UpdateCanvas()
        else
            -- API error: retry up to 3 times then skip
            State.retryCount = State.retryCount + 1
            if State.retryCount >= 3 then
                State.gameStratDone[idx] = true
                State.retryCount = 0
                State.gameStratIdx = (idx % #State.gameStrategies) + 1
            end
        end

        -- Final check if ALL strategies are done
        local allDone = true
        for i = 1, #State.gameStrategies do
            if not State.gameStratDone[i] then allDone = false; break end
        end
        if allDone then
            State.hasMore = false
            StatusLabel.Text = string.format("🎯 %d scripts found (all loaded)", State.totalLoaded)
        end

        State.isLoading = false
    end)
end

local function LoadMore()
    if State.isLoading or not State.hasMore then return end
    if State.isGameSearch then
        LoadNextGamePage()
    else
        LoadNextSearchPage()
    end
end

-- Build game search strategies
local function BuildStrategies(gameName, gameId, universeId)
    local strats = {}

    -- 1: game mode search (website method)
    table.insert(strats, {
        name = "game_mode",
        buildUrl = function(p)
            return string.format("https://scriptblox.com/api/script/search?q=%s&mode=game&page=%d&max=20",
                HttpService:UrlEncode(gameName), p)
        end,
        filterById = true
    })

    -- 2: normal name search
    table.insert(strats, {
        name = "name_search",
        buildUrl = function(p)
            return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                HttpService:UrlEncode(gameName), p)
        end,
        filterById = true
    })

    -- 3: filter API
    table.insert(strats, {
        name = "filter_api",
        buildUrl = function(p)
            return string.format("https://scriptblox.com/api/script/fetch?page=%d&max=20&filters.game=%d", p, gameId)
        end,
        filterById = false
    })

    -- 4: game ID search
    table.insert(strats, {
        name = "id_search",
        buildUrl = function(p)
            return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                HttpService:UrlEncode(tostring(gameId)), p)
        end,
        filterById = true
    })

    -- 5: cleaned name
    local clean = gameName:gsub("[^%w%s]", ""):gsub("%s+", " ")
    if clean ~= "" and clean ~= gameName then
        table.insert(strats, {
            name = "clean_name",
            buildUrl = function(p)
                return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                    HttpService:UrlEncode(clean), p)
            end,
            filterById = true
        })
    end

    -- 6: words
    local words = {}
    for w in gameName:gmatch("%S+") do table.insert(words, w) end

    if #words >= 2 then
        local tw = words[1].." "..words[2]
        table.insert(strats, {
            name = "two_words",
            buildUrl = function(p)
                return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                    HttpService:UrlEncode(tw), p)
            end,
            filterById = true
        })
    end

    if #words > 2 then
        local short = table.concat(words, " ", 1, 3)
        table.insert(strats, {
            name = "three_words",
            buildUrl = function(p)
                return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                    HttpService:UrlEncode(short), p)
            end,
            filterById = true
        })
    end

    if #words >= 1 and #words[1] > 3 then
        table.insert(strats, {
            name = "first_word",
            buildUrl = function(p)
                return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                    HttpService:UrlEncode(words[1]), p)
            end,
            filterById = true
        })
    end

    -- universe ID
    if universeId and universeId ~= gameId and universeId ~= 0 then
        table.insert(strats, {
            name = "universe",
            buildUrl = function(p)
                return string.format("https://scriptblox.com/api/script/search?q=%s&page=%d&max=20",
                    HttpService:UrlEncode(tostring(universeId)), p)
            end,
            filterById = true
        })
    end

    return strats
end

-- Search
local function Search(query, mode)
    ClearContent(); FullReset(); SetCopyVisible(false)
    LoadingFrame.Visible = true; StatusLabel.Text = "🔍 Searching..."
    State.currentQuery = query; State.currentMode = mode

    task.spawn(function()
        local url
        if mode then
            url = string.format("https://scriptblox.com/api/script/fetch?page=1&max=%d&mode=%s", State.maxPerPage, mode)
        elseif query and query ~= "" then
            url = string.format("https://scriptblox.com/api/script/search?q=%s&page=1&max=%d", HttpService:UrlEncode(query), State.maxPerPage)
        else
            LoadingFrame.Visible = false; StatusLabel.Text = "⚠️ Enter a search term"; return
        end

        local result = HttpRequest(url)
        LoadingFrame.Visible = false

        if result and result.result then
            local scripts = result.result.scripts or {}
            State.totalPages = result.result.totalPages or 1
            State.totalFromApi = result.result.total or 0

            if #scripts > 0 then
                for _, d in ipairs(scripts) do
                    local uid = d._id or d.slug or ""
                    if uid ~= "" and not State.seenIds[uid] then
                        State.seenIds[uid] = true
                        CreateCard(d, State.totalLoaded + 1)
                    end
                end
                State.currentPage = 2
                State.hasMore = State.currentPage <= State.totalPages
                StatusLabel.Text = string.format("📊 %d / %s loaded", State.totalLoaded, FormatNumber(State.totalFromApi))
                UpdateCanvas()
            else
                StatusLabel.Text = "❌ No scripts found"; State.hasMore = false
            end
        else
            StatusLabel.Text = "⚠️ Error loading"
        end
    end)
end

-- This Game search
local function SearchThisGame()
    ClearContent(); FullReset(); SetCopyVisible(true)
    LoadingFrame.Visible = true

    local gid, gname, uid = GetCurrentGameInfo()
    CurrentGameId = gid; CurrentGameName = gname; CurrentUniverseId = uid
    State.currentGameId = gid; State.currentGameName = gname
    State.isGameSearch = true; State.seenIds = {}

    StatusLabel.Text = "🎯 Searching " .. gname .. "..."
    GameInfoLabel.Text = "🎮 " .. gname .. " (ID: " .. gid .. ")"

    -- Build strategies
    State.gameStrategies = BuildStrategies(gname, gid, uid)
    State.gameStratIdx = 1; State.emptyStreak = 0; State.retryCount = 0

    -- Initialize per-strategy state
    for i = 1, #State.gameStrategies do
        State.gameStratPage[i] = 1
        State.gameStratMaxPage[i] = 999
        State.gameStratDone[i] = false
    end

    task.spawn(function()
        -- Initial fast load: load page 1 of every strategy
        for i, strat in ipairs(State.gameStrategies) do
            local url = strat.buildUrl(1)
            local result = HttpRequest(url)

            if result and result.result and result.result.scripts then
                local scripts = result.result.scripts or {}
                local apiPages = result.result.totalPages or 1
                State.gameStratMaxPage[i] = apiPages

                if #scripts == 0 then
                    State.gameStratDone[i] = true
                else
                    for _, sd in ipairs(scripts) do
                        local shouldAdd = false
                        if strat.filterById then
                            if sd.game then
                                local sid = sd.game.gameId or sd.game.placeId or sd.game.id
                                if sid and tonumber(sid) == tonumber(gid) then shouldAdd = true end
                            end
                        else shouldAdd = true end

                        if shouldAdd then
                            local uniqueId = sd._id or sd.slug or ""
                            if uniqueId ~= "" and not State.seenIds[uniqueId] then
                                State.seenIds[uniqueId] = true
                                CreateCard(sd, State.totalLoaded + 1)
                            end
                        end
                    end

                    State.gameStratPage[i] = 2
                    if 2 > apiPages then State.gameStratDone[i] = true end
                end
            else
                State.gameStratDone[i] = true
            end

            StatusLabel.Text = string.format("🎯 Scanning %d/%d strategies... (%d found)",
                i, #State.gameStrategies, State.totalLoaded)
            task.wait(0.05)
        end

        -- Now load page 2 and 3 of active strategies for more initial results
        for pass = 2, 3 do
            for i, strat in ipairs(State.gameStrategies) do
                if State.gameStratDone[i] then continue end
                local p = State.gameStratPage[i]
                if p ~= pass then continue end

                local url = strat.buildUrl(p)
                local result = HttpRequest(url)

                if result and result.result and result.result.scripts then
                    local scripts = result.result.scripts or {}
                    if #scripts == 0 then
                        State.gameStratDone[i] = true
                    else
                        for _, sd in ipairs(scripts) do
                            local shouldAdd = false
                            if strat.filterById then
                                if sd.game then
                                    local sid = sd.game.gameId or sd.game.placeId or sd.game.id
                                    if sid and tonumber(sid) == tonumber(gid) then shouldAdd = true end
                                end
                            else shouldAdd = true end

                            if shouldAdd then
                                local uniqueId = sd._id or sd.slug or ""
                                if uniqueId ~= "" and not State.seenIds[uniqueId] then
                                    State.seenIds[uniqueId] = true
                                    CreateCard(sd, State.totalLoaded + 1)
                                end
                            end
                        end
                        State.gameStratPage[i] = p + 1
                        if State.gameStratPage[i] > State.gameStratMaxPage[i] then
                            State.gameStratDone[i] = true
                        end
                    end
                else
                    State.gameStratDone[i] = true
                end
                task.wait(0.05)
            end
        end

        LoadingFrame.Visible = false

        -- Check if anything is left
        local anyActive = false
        for i = 1, #State.gameStrategies do
            if not State.gameStratDone[i] then anyActive = true; break end
        end

        State.hasMore = anyActive

        if State.totalLoaded > 0 then
            StatusLabel.Text = string.format("🎯 %d scripts found%s",
                State.totalLoaded, State.hasMore and " (scroll for more)" or " (all loaded)")
        else
            StatusLabel.Text = "❌ No scripts found for " .. gname
            State.hasMore = false
        end

        UpdateCanvas()
    end)
end

-- =============================================
-- SCROLL DETECTION - RELIABLE, NO STUCK
-- =============================================

-- Single background loop handles all loading
task.spawn(function()
    while ScreenGui.Parent do
        task.wait(0.25)

        if not MainFrame.Visible then continue end
        if State.isLoading or not State.hasMore then continue end
        if ModalOverlay.Visible then continue end

        local scrollPos = Content.CanvasPosition.Y
        local canvasH = Content.CanvasSize.Y.Offset
        local frameH = Content.AbsoluteSize.Y

        -- If content is shorter than frame, always load more
        if canvasH <= frameH + 50 then
            if State.hasMore then
                LoadMore()
            end
            continue
        end

        -- Load when within 400px of bottom
        local distFromBottom = canvasH - scrollPos - frameH
        if distFromBottom < 400 then
            LoadMore()
        end
    end
end)

-- Also trigger on scroll change for responsiveness
Content:GetPropertyChangedSignal("CanvasPosition"):Connect(function()
    if State.isLoading or not State.hasMore then return end

    local scrollPos = Content.CanvasPosition.Y
    local canvasH = Content.CanvasSize.Y.Offset
    local frameH = Content.AbsoluteSize.Y

    if canvasH - scrollPos - frameH < 300 then
        task.defer(LoadMore)
    end
end)

-- Events
SearchBtn.MouseButton1Click:Connect(function()
    local t = SearchBox.Text; if t and t ~= "" then Search(t, nil) end
end)
SearchBox.FocusLost:Connect(function(e)
    if e then local t = SearchBox.Text; if t and t ~= "" then Search(t, nil) end end
end)
FreeTab.MouseButton1Click:Connect(function() SearchBox.Text = ""; Search(nil, "free") end)
ThisGameTab.MouseButton1Click:Connect(function() SearchBox.Text = ""; SearchThisGame() end)
RefreshTab.MouseButton1Click:Connect(function()
    if State.isGameSearch then SearchThisGame()
    elseif State.currentMode then Search(nil, State.currentMode)
    elseif State.currentQuery and State.currentQuery ~= "" then Search(State.currentQuery, nil)
    else Search(nil, "free") end
end)

print("═══════════════════════════════════════")
print("✅ ScriptBlox UI - Infinite Scroll Fixed!")
print("🎮 " .. CurrentGameName .. " | ID: " .. CurrentGameId)
print("═══════════════════════════════════════")
