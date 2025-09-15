local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/tbao143/Library-ui/refs/heads/main/Redzhubui"))()

local Window = redzlib:MakeWindow({
    Title = "K7 HUB",
    SubTitle = "by K7 ALI",
    SaveFolder = "testando | redz lib v5.lua"
})

Window:AddMinimizeButton({
    Button = { Image = "rbxassetid://91443342659903", BackgroundTransparency = 0 },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

-- تبويبات
local Tab1 = Window:MakeTab({"HOME 🏡", "info"})
Tab1:AddDiscordInvite({
    Name = "سيرفر ديسكورد",
    Description = "نرحب بكم في سيرفرنا",
    Logo = "rbxassetid://91443342659903",
    Invite = "https://discord.gg/GuE95jqjNr",
})
Window:SelectTab(Tab1)

local Tab2 = Window:MakeTab({"تخريب", "bomb"})
local Tab3 = Window:MakeTab({"سكربتات عشوائيه", "plane"})
local Tab4 = Window:MakeTab({"المتعه", "fun"})
local Tab5 = Window:MakeTab({"سكنات", "shirt"})
local Tab6 = Window:MakeTab({"الاجسام", "shirt"})
local Tab7 = Window:MakeTab({"الاغاني مجانيه", "music"})

-- تعديل RolePlay Name و Bio
local args = { [1] = "RolePlayName", [2] = "ســكــربــت الــمــطــور عــلـي <K7>" }
game:GetService("ReplicatedStorage").RE:FindFirstChild("1RPNam1eTex1t"):FireServer(unpack(args))
wait(0.1)
local args = { [1] = "RolePlayBio", [2] = "سكربت قيد صيانه🌹🤍" }
game:GetService("ReplicatedStorage").RE:FindFirstChild("1RPNam1eTex1t"):FireServer(unpack(args))
wait(0.5)

-- إضافة أزرار سكربتات عشوائيه
Tab3:AddButton({
    Name = "كرار",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Brookhaven-RP-K0-41546"))()
    end
})

Tab3:AddButton({
    Name = "VR7",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-VR7-45290"))()
    end
})

Tab3:AddButton({
    Name = "جـ*لــغ",
    Callback = function()
        loadstring(game:HttpGet("https://pastefy.app/YZoglOyJ/raw"))()
    end
})

Tab3:AddButton({
    Name = "محمد F2",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-K7-HUB-34537"))()
    end
})

Tab3:AddButton({
    Name = "DemoZ",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Brookhaven-RP-DemoV-46268"))()
    end
})

Tab3:AddButton({
    Name = "مارتن",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Brookhaven-RP-MARTIN-IRAQ-31476"))()
    end
})

Tab3:AddButton({
    Name = "مايكي",
    Callback = function()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-MIKEY-IRAQ-45995"))()
    end
})

-- تبويب الأغاني Bypass + تحكم كامل
local songs = {
    ["صلو على نبي"] = 1845554015,
    ["اه (Bypass)"] = 9127118042,
    ["زيج عراقي 😹 (Bypass)"] = 9272612363,
    ["نيوو هيلو 😹"] = 4503761646,
    ["كيوط Bypass"] = 9064898742,
    ["سونيك"] = 1839246711
}

local selectedSong = nil
local currentSound = nil
local loopEnabled = false
local currentVolume = 5

Tab7:AddDropdown({
    Name = "اختيار أغنية",
    Options = {"صلو على نبي", "اه (Bypass)", "زيج عراقي 😹 (Bypass)", "نيوو هيلو 😹", "كيوط Bypass", "سونيك"},
    Callback = function(option)
        selectedSong = option
    end
})

-- زر تشغيل
Tab7:AddButton({
    Name = "تشغيل الأغنية",
    Callback = function()
        if selectedSong then
            local id = songs[selectedSong]

            -- إزالة أي صوت سابق
            if currentSound then
                currentSound:Destroy()
            end

            -- إنشاء الصوت الجديد
            local sound = Instance.new("Sound")
            sound.Name = "K7Song"
            sound.SoundId = "rbxassetid://"..id
            sound.Volume = currentVolume
            sound.Looped = loopEnabled
            sound.Parent = workspace
            sound:Play()

            currentSound = sound
        end
    end
})

-- زر تكرار
Tab7:AddButton({
    Name = "تكرار / إلغاء التكرار",
    Callback = function()
        loopEnabled = not loopEnabled
        if currentSound then
            currentSound.Looped = loopEnabled
        end
    end
})

-- زر إيقاف
Tab7:AddButton({
    Name = "إيقاف الأغنية",
    Callback = function()
        if currentSound then
            currentSound:Destroy()
            currentSound = nil
        end
    end
})

-- شريط تحكم بالصوت
Tab7:AddSlider({
    Name = "مستوى الصوت",
    Min = 1,
    Max = 10,
    Default = 5,
    Callback = function(value)
        currentVolume = value
        if currentSound then
            currentSound.Volume = value
        end
    end
})
