local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local library = loadstring(game:HttpGet("https://pastefy.app/ud7GghOq/raw", true))()
local devv   = require(game:GetService("ReplicatedStorage").devv)
local Signal = devv.load("Signal")
game.TextChatService.ChatWindowConfiguration.Enabled = true
game:GetService("RunService").Heartbeat:Connect(function()
workspace.CurrentCamera.FieldOfView = 120
end)


本地函数isFriend(TargetPlayer)返回localPlayer:IsFriendsWith(TargetPlayer。userid)结束本地函数teleportBehindTarget(TargetPlayer)本地targetCharacter=targetPlayer。如果不是targetCharacter，则返回end如果targetCharacter:FindFirstChild('ForceField')或isFriend(TargetPlayer)，则返回end本地targetRoot=targetCharacter:FindFirstChild("HumanoidRootPart")本地localCharacter=localPlayer.字符本地localRoot=localCharacter和localCharacter:FindFirstChild("HumanoidRootPart")如果targetRoot和localRoot然后本地behindCFrame=targetRoot.CFrame*cframe.新(0，0，3)localRoot.cframe=behindCFrame结束本地函数启动TeleportLoop()如果teleportLoop则teleportLoop：断开()结束teleportLoop=RunService。心跳：连接(函数()_，ipair中的player(players:GetPlayers())如果player~=localPlayer，则teleportBehindTarget(player)任务。等待(1)结束结束结束)结束本地函数停止TeleportLoop()如果teleportLoop，则teleportLoop：断开()teleportLoop=nil结束

本地玩家=游戏：GetService(“玩家”)
本地RunService=game:GetService("RunService")
本地devv=required(游戏：GetService('ReplicatedStorage').devv)
本地项目=devv.load('v3item')

本地速度=1本地tpEnabled=真实本地心跳连接=零本地字符，仿人本地函数setupCharacter()字符=LocalPlayer。性格如果字符，则humanoid=字符：WaitForChild("Humanoid")人形。Dief：连接(函数()重复task.wait()直到LocalPlayer.Character~=nilsetupCharacter()如果tpEnabled，则startTPWalk()结束end)结束本地函数startTPWalk()如果心跳连接，则心跳连接：断开连接()结束心跳连接=运行服务。心跳：连接(函数()如果不是tpEnabled或不是性格或不是人类的或humanid.Health<=0，则返回end如果humanid.MoveDirection.Magnitude>0，则本地currentCFrame=character.PrimaryPart.CFrame本地newPosition=currentCFrame。position+(humanid。MoveDirection*速度)字符：SetPrimaryPartCFrame(cframe.new(newPosition)*currentCFrame.rotation)结束end)结束本地函数stopTPWalk()if heartbeatConnection then heartbeatConnection:Disconnect()heartbeatConnection=nil结束LocalPlayer.CharacterAdded:Connect(函数(newCharacter)character=newCharactersetupCharacter()end)setupCharacter()

本地{}autoCollectConnections{}=本地功能setupAutoCollect(toggleVar，itemNames，sizeFilter，toggleName)返回函数(状态)toggleVar=state if state然后if autoCollectConnections[toggleName]然后选择autoCollectConnections[toggleName]：断开连接()结束autoCollectConnections[toggleName]=RunService.Heartbeat：连接(函数()如果字符和humanoidRootPart，则本地收集=_为false，成对项目(工作区。游戏。实体。ItemPickup:GetChildren())do为_，成对部分(项目：GetDescendants())做如果(部分：Isa("网格部分")或部分：Isa("部分"))则本地prompt=part:FindFirstChildOfClass("ProximityPrompt")，如果如果type(itemNames)=="table"，则提示本地matchName=false_，成对名称(项目名称)，如果出现提示，则执行。ObjectText==名称，则matchName=true中断结束，否则matchName=prompt.ObjectText===项名称结束本地matchSize=true如果出现提示，则执行sizeFilter然后matchSize=part.Size==sizeFilter结束如果matchName和matchSize然后humanoidRootPart.cframe=part.cframe*cframe.新建(0，0)task.wait(0.1)用于I=1，10Do fireproximity提示(提示)任务.等待(0.1)结束收集=真断开结束结束如果已收集则断端如果已收集则断点端类人RootPart.cframe=cframe。新(1881.17371，-45.2568588,-183.409271)end end end)else if autoCollectConnections[toggleName]然后选择autoCollectConnections[toggleName]：Disconnect()autoCollectConnections[toggleName]=零端端端本地玩家=游戏：GetService(“玩家”)本地玩家=玩家。本地玩家如果不是玩家，则players:GetPropertyChangedSignal("LocalPlayer")：Wait()player=players。LocalPlayer结束字符添加(字符)本地上的本地函数humanoid=character:WaitForChild("Humanoid"，10)character:WaitForChild("HumanoidRootPart"，10)如果类人然后类人。如果玩家.角色然后打开角色添加(玩家.角色)结束，则使用跳转功率=真实结束运动员。添加的字符：连接(onCharacterAdded)
本地玩家=游戏：GetService(“玩家”)
本地RunService=game:GetService("RunService")
本地SnowRUN=游戏：GetService("RunService")
本地b1=要求(游戏：GetService('ReplicatedStorage').dev).加载('v3item')。库存。项目
本地窗口=库：新建(“雪域”)
本地选项卡=窗口：tab("封禁信息")
局部节=制表符：节("封禁信息"，正确)
本地banReasonLabel=部分：标签("封禁原因：无")
本地banCountLabel=部分：标签("封禁次数：无")
本地isBannedLabel=部分：标签("是否封禁：否")
local banTimeLabel=section:Label("封禁时间：无")
本地unbanTimeLabel=部分：标签("解封时间：无")
本地函数FMT(ts)返回os.date("%Y-%m-%d%H：%M：%S"，ts)结束本地函数a123()本地ban原因=nil本地ban计数=nil本地isbaned=false本地Banat=零本地unbanAt=零本地剩余时间=对于_，ipair为零中的条目(getgc(true))do if type(entry)=="table"，则本地原因=RawGet(条目，"shadowbaned")if原因，则ban原因=原因isbaned=真实结束本地计数=RawGet(条目，"numshadowban")如果计数，则banCount=t字符串(计数)isbaned=真实结束本地at=RawGet(条目，"shadowbanedAt”)如果在，则Banat=fmt(at)结束本地exes=RawGet(条目，"shadowbanedExpires")如果exes，则unbanAt=f mt(exes)local now=os.time()local rem=exes-如果rem>0，则本地d=数学楼层(rem/86400)；rem=rem%86400本地H=数学地板(rem/3600)；rem=rem%3600本地m=数学楼层(rem/60)；REM=rem%60本地s=rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem rem时间=字符串。格式("%d天%d小时%d分%d秒"，D，H，m，s)否则remingTime="已过期"结束结束结束banReasonLabel.Text="封禁原因："..(ban原因或"无")banCountLabel.Text="封禁次数："..(banCount或"无")是BannedLabel.text="是否封禁："。.(isbaned和"是"或"否")banTimeLabel.text="封禁时间："..(巴纳特或"无")unbanTimeLabel.text="解封时间："..(unbanAt或"无")返回isbaned，ban原因，ban计数，Banat，unbanAt，剩余时间结束任务.spawn(函数()a123()end)
本地玩家=游戏：GetService(“玩家”)
本地RunService=game:GetService("RunService")
本地SnowRUN=游戏：GetService("RunService")播放器：按钮("透视ESP"，函数()
本地函数isFriend(TargetPlayer)返回localPlayer:IsFriendsWith(TargetPlayer。userid)结束本地函数teleportBehindTarget(TargetPlayer)本地targetCharacter=targetPlayer。如果不是targetCharacter，则返回end如果targetCharacter:FindFirstChild('ForceField')或isFriend(TargetPlayer)，则返回end本地targetRoot=targetCharacter:FindFirstChild("HumanoidRootPart")本地localCharacter=localPlayer.字符本地localRoot=localCharacter和localCharacter:FindFirstChild("HumanoidRootPart")如果targetRoot和localRoot然后本地behindCFrame=targetRoot.CFrame*cframe.新(0，0，3)localRoot.cframe=behindCFrame结束本地函数启动TeleportLoop()如果teleportLoop则teleportLoop：断开()结束teleportLoop=RunService。心跳：连接(函数()_，ipair中的player(players:GetPlayers())如果player~=localPlayer，则teleportBehindTarget(player)任务。等待(1)结束结束结束)结束本地函数停止TeleportLoop()如果teleportLoop，则teleportLoop：断开()teleportLoop=nil结束。大小=UDim2.新建(1，0，1，0)textLabel。字体=枚举。字体。哥谭粗体TextLabel。textSize=8TextLabel。TextColor3=CoLoR3。新建(1，0，0)textLabel.TextStrokeColor3=Color3.东北W(0，0，0)textLabel。TextStrokeTransparency=0.3textLabel.背景透明度=1TextLabel.TextYAlignment=枚举。TextYAlignment。顶端textLabel.Parent=公告牌本地heartbeatConn=运行服务。心跳：如果不是字符，则连接(函数()。父级则连接heartbeatConn：断开连接()返回结束updateNametag(播放器，TextLabel，head)结束)表。插入(播放器连接[运动员]TextYAlignment=枚举。TextYAlignment。顶端textLabel.Parent=公告牌本地heartbeatConn=运行服务。心跳：如果不是字符，则连接(函数()。父级则连接heartbeatConn：断开连接()返回结束updat背景透明度=1TextLabel.TextYAlignment=枚举。TextYAlignment。顶端textLabel.Parent=公告牌本地heartbeatConn=运行服务。心跳：如果不是字符，则连接(函数()。父级则连接heartbeatConn：断开连接()返回结束updateNametag(播放器，TextLabel，head)结束)表。插入(播放器连接[运动员]TextYAlignment=枚举。TextYAlignment。顶端textLabel.Parent=公告牌本地heartbeatConn=运行服务。心跳：如果不是字符，则连接(函数()。父级则连接heartbeatConn：断开连接()返回结束updateNametag(播放器，TextLabel，head)结束)表。插入(播放器连接_，父级)如果父==无，则公告牌：销毁()heartbeatConnect()字符删除了连接()结束结束)表格。插入(playerConnections[运动员]，characterRemovedConn)结束如果玩家，角色，则setupCharacter(player.Character)结束本地charAddedConn=player.CharacterAdded：连接(setupCharacter)表。插入(playerConnections[运动员]，charAddedConn)结束局部函数removeNametag(播放器)如果playerConnections[运动员]然后用于_，在ipairs中连接(playerConnections[运动员]，heartbeatConn)本地字符RemovedConn字符RemovedConn=字符。AncestryChanged：连接(函数([运动员]=nil结束如果玩家.角色然后本地头=玩家.角色：FindFirstChild("Head")如果head，则本地名片=head[运动员]，characterRemovedConn)结束如果玩家，角色，则setupCharacter(player.Character)结束本地charAddedConn=player.CharacterAdded：连接(setupCharacter)表。插入(playerConnections[运动员]，charAddedConn)结束局部函数removeNametag(播放器)如果playerConnections[运动员]然后用于_，在ipairs中连接(playerConnections[运动员]，heartbeatConn)本地字符RemovedConn字符RemovedConn=字符。AncestryChanged：连接(函数([运动员]=nil结束如果玩家.角色然后本地头=玩家.角色：FindFirstChild("Head")如果head，则本地名片=head:FindFirstChild("PlayerNametag")如果head名片然后名片：销毁()结束结束结束玩家.PlayerAdded：连接(函数(玩家)创建名片(玩家)本地leingConn leingConn=player.AncestryChanged:Connect(函数(_，父级)如果父==无，则removeNametag(播放器)离开连接：断开()端结束)结束)用于_，ipairs中的玩家(玩家：GetPlayers())做，如果运动员~=LocalPlayer，则创建名片(player)本地离开Con离开Conn=player.AncestryChanged:Connect(函数(_，父项)如果父==无，则removeNametag(播放器)离开连接：断开()结束结束)结束LocalPlayer。字符添加：连接(函数(字符)LocalCharacter=字符LocalHead=字符：WaitForChild("Head")结束)_，父级)如果父==无，则removeNametag(播放器)离开连接：断开()端结束)结束)用于_，ipairs中的玩家(玩家：GetPlayers())做，如果运动员~=LocalPlayer，则创建名片(player)本地离开Con离开Conn=player.AncestryChanged:Connect(函数(_，父项)如果父==无，则removeNametag(播放器)离开连接：断开()结束结束)结束LocalPlayer。字符添加：连接(函数(字符)LocalCharacter=字符LocalHead=字符：WaitForChild("Head")结束)
结束)
播放器：滑块('加速设置'，'SpeedSlider'，1，1，15，假，函数(值)
速度=值
结束)
player:Toggle("速度开关"，"speed"，false，function(value)
tpEnabled=
