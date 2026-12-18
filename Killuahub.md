pcall(function()
local lp=game:GetService("Players").LocalPlayer
local g=Instance.new("ScreenGui")
g.Name="KilluaBeacon"
g.ResetOnSpawn=false
g.DisplayOrder=9000
g.Parent=lp:WaitForChild("PlayerGui")
local l=Instance.new("TextLabel")
l.Size=UDim2.fromOffset(230,30)
l.Position=UDim2.new(0.5,-115,0,8)
l.BackgroundColor3=Color3.fromRGB(105,40,200)
l.TextColor3=Color3.new(1,1,1)
l.Font=Enum.Font.GothamBold
l.TextSize=14
l.Text="Killua Hub iniciando..."
l.Parent=g
Instance.new("UICorner",l).CornerRadius=UDim.new(0,8)
task.delay(4,function()
g:Destroy()
end)
end)
local function _gp(_gq)
pcall(function()
local _gr="Killua Hub - erro:\n"..tostring(_gq)
if setclipboard then pcall(setclipboard,_gr)end
pcall(function()
game:GetService("StarterGui"):SetCore("SendNotification",{
Title="Killua Hub - erro",
Text=string.sub(tostring(_gq),1,200),
Duration=20,
})
end)
local _jU=game:GetService("Players").LocalPlayer
local _bi=Instance.new("ScreenGui")
_bi.Name="KilluaError"
_bi.ResetOnSpawn=false
_bi.IgnoreGuiInset=true
_bi.DisplayOrder=2000
local _jV=pcall(function()
_bi.Parent=_jU:WaitForChild("PlayerGui")
end)
if not _jV or not _bi.Parent then
_bi.Parent=game:GetService("CoreGui")
end
local _bj=Instance.new("Frame")
_bj.Size=UDim2.new(0.92,0,0.55,0)
_bj.Position=UDim2.new(0.04,0,0.2,0)
_bj.BackgroundColor3=Color3.fromRGB(28,10,20)
_bj.BorderSizePixel=0
_bj.Parent=_bi
Instance.new("UICorner",_bj).CornerRadius=UDim.new(0,12)
local _ek=Instance.new("UIStroke")
_ek.Color=Color3.fromRGB(255,70,100)
_ek.Thickness=2
_ek.Parent=_bj
local _S=Instance.new("TextLabel")
_S.Size=UDim2.new(1,-24,1,-52)
_S.Position=UDim2.fromOffset(12,40)
_S.BackgroundTransparency=1
_S.Font=Enum.Font.Code
_S.TextSize=13
_S.TextWrapped=true
_S.TextXAlignment=Enum.TextXAlignment.Left
_S.TextYAlignment=Enum.TextYAlignment.Top
_S.TextColor3=Color3.fromRGB(255,220,228)
_S.Text=_gr.."\n\n(ja copiado para a area de transferencia)"
_S.Parent=_bj
local _8=Instance.new("TextButton")
_8.Size=UDim2.fromOffset(60,26)
_8.Position=UDim2.new(1,-72,0,8)
_8.BackgroundColor3=Color3.fromRGB(255,70,100)
_8.Font=Enum.Font.GothamBold
_8.TextSize=13
_8.TextColor3=Color3.new(1,1,1)
_8.Text="Fechar"
_8.Parent=_bj
Instance.new("UICorner",_8).CornerRadius=UDim.new(0,8)
_8.MouseButton1Click:Connect(function()_bi:Destroy()end)
end)
end
local function _gs(e)
if debug and debug.traceback then return debug.traceback(tostring(e),2)end
return tostring(e)
end
local _gt=false
local _el=false
do
local _jW="KILLUA_LINDO6742"
local _gu="KEY_ADMIN"
local _gv="OWNER_KEY67"
local _cc="KilluaHub_key.txt"
local function _jX()
local _jY=game:GetService("Players")
local _jZ=game:GetService("CoreGui")
local _C=game:GetService("TweenService")
local lp=_jY.LocalPlayer
local function _gw(_j0)
local t=string.upper(tostring(_j0 or""))
t=t:gsub("[^%w_]","")
return t
end
local function _gx(k)
return k==_jW or k==_gu or k==_gv
end
local function _gy()
pcall(function()
if delfile and isfile then
if isfile(_cc)then delfile(_cc)end
elseif writefile then
writefile(_cc,"")
end
end)
end
local _em=""
if isfile and readfile then
pcall(function()
if isfile(_cc)then
_em=_gw(readfile(_cc))
end
end)
end
local _gz=_gx(_em)
local _K=Color3.fromRGB(105,40,200)
local _gA=Color3.fromRGB(70,35,175)
local _dd=Color3.fromRGB(165,45,170)
local _cd=Color3.fromRGB(255,255,255)
local _gB=Color3.fromRGB(32,16,70)
local _cv=Color3.fromRGB(110,95,150)
local _gC=Color3.fromRGB(150,140,180)
local _j1=Color3.fromRGB(20,140,80)
local _j2=Color3.fromRGB(205,30,80)
local _T=Instance.new("ScreenGui")
_T.Name="KilluaKey"
_T.ResetOnSpawn=false
_T.IgnoreGuiInset=true
_T.DisplayOrder=1000
local _j3=pcall(function()
_T.Parent=lp:WaitForChild("PlayerGui")
end)
if not _j3 or not _T.Parent then
_T.Parent=_jZ
end
local _bk=Instance.new("TextButton")
_bk.Size=UDim2.fromScale(1,1)
_bk.BackgroundColor3=Color3.fromRGB(255,255,255)
_bk.BackgroundTransparency=1
_bk.BorderSizePixel=0
_bk.Text=""
_bk.AutoButtonColor=false
_bk.Parent=_T
local _bC=Instance.new("Frame")
_bC.AnchorPoint=Vector2.new(0.5,0.5)
_bC.Position=UDim2.fromScale(0.5,0.5)
_bC.Size=UDim2.fromOffset(354,346)
_bC.BackgroundTransparency=1
_bC.Parent=_T
Instance.new("UICorner",_bC).CornerRadius=UDim.new(0,26)
local _de=Instance.new("UIStroke")
_de.Color=_K
_de.Thickness=8
_de.Transparency=0.82
_de.Parent=_bC
local _df=Instance.new("UIScale")
_df.Scale=0.88
_df.Parent=_bC
local _h=Instance.new("Frame")
_h.AnchorPoint=Vector2.new(0.5,0.5)
_h.Position=UDim2.fromScale(0.5,0.5)
_h.Size=UDim2.fromOffset(340,332)
_h.BackgroundColor3=Color3.fromRGB(255,255,255)
_h.BorderSizePixel=0
_h.Active=true
_h.Parent=_T
Instance.new("UICorner",_h).CornerRadius=UDim.new(0,22)
local _en=Instance.new("UIGradient")
_en.Rotation=90
_en.Color=ColorSequence.new(Color3.fromRGB(255,255,255),Color3.fromRGB(238,232,252))
_en.Parent=_h
local _dg=Instance.new("UIScale")
_dg.Scale=0.88
_dg.Parent=_h
local _dh=Instance.new("UIStroke")
_dh.Thickness=2.5
_dh.Color=_cd
_dh.Parent=_h
local _eo=Instance.new("UIGradient")
_eo.Color=ColorSequence.new({
ColorSequenceKeypoint.new(0,_K),
ColorSequenceKeypoint.new(0.35,_dd),
ColorSequenceKeypoint.new(0.7,_gA),
ColorSequenceKeypoint.new(1,_K),
})
_eo.Parent=_dh
_C:Create(_eo,
TweenInfo.new(4,Enum.EasingStyle.Linear,Enum.EasingDirection.In,-1),
{Rotation=360}):Play()
local _U=Instance.new("TextButton")
_U.Size=UDim2.fromOffset(28,28)
_U.Position=UDim2.new(1,-38,0,10)
_U.BackgroundColor3=Color3.fromRGB(236,230,250)
_U.Font=Enum.Font.GothamBold
_U.TextSize=13
_U.TextColor3=_cv
_U.Text="X"
_U.AutoButtonColor=false
_U.Parent=_h
Instance.new("UICorner",_U).CornerRadius=UDim.new(1,0)
local _bl=Instance.new("Frame")
_bl.AnchorPoint=Vector2.new(0.5,0)
_bl.Position=UDim2.new(0.5,0,0,22)
_bl.Size=UDim2.fromOffset(56,56)
_bl.BackgroundColor3=_cd
_bl.BorderSizePixel=0
_bl.Parent=_h
Instance.new("UICorner",_bl).CornerRadius=UDim.new(0,18)
local _ep=Instance.new("UIGradient")
_ep.Rotation=45
_ep.Color=ColorSequence.new(_K,_dd)
_ep.Parent=_bl
local _bD=Instance.new("TextLabel")
_bD.Size=UDim2.fromScale(1,1)
_bD.BackgroundTransparency=1
_bD.Font=Enum.Font.GothamBold
_bD.TextSize=32
_bD.TextColor3=_cd
_bD.Text="K"
_bD.Parent=_bl
local _di=Instance.new("UIStroke")
_di.Color=Color3.fromRGB(90,30,170)
_di.Thickness=1.5
_di.Transparency=0.4
_di.Parent=_bD
local _bm=Instance.new("TextLabel")
_bm.Size=UDim2.new(1,0,0,30)
_bm.Position=UDim2.fromOffset(0,88)
_bm.BackgroundTransparency=1
_bm.Font=Enum.Font.GothamBold
_bm.TextSize=24
_bm.TextColor3=_gB
_bm.Text="KILLUA HUB"
_bm.Parent=_h
local _dj=Instance.new("UIStroke")
_dj.Color=_K
_dj.Thickness=2
_dj.Transparency=1
_dj.Parent=_bm
local _bE=Instance.new("TextLabel")
_bE.Size=UDim2.new(1,0,0,16)
_bE.Position=UDim2.fromOffset(0,119)
_bE.BackgroundTransparency=1
_bE.Font=Enum.Font.GothamMedium
_bE.TextSize=12
_bE.TextColor3=_cv
_bE.Text="Prison Life  |  acesso por key"
_bE.Parent=_h
local _bn=Instance.new("Frame")
_bn.Position=UDim2.fromOffset(20,150)
_bn.Size=UDim2.new(1,-40,0,46)
_bn.BackgroundColor3=Color3.fromRGB(244,240,252)
_bn.BorderSizePixel=0
_bn.Parent=_h
Instance.new("UICorner",_bn).CornerRadius=UDim.new(0,13)
local _ce=Instance.new("UIStroke")
_ce.Color=_K
_ce.Thickness=1.5
_ce.Transparency=0.35
_ce.Parent=_bn
local _9=Instance.new("TextLabel")
_9.Position=UDim2.fromOffset(9,12)
_9.Size=UDim2.fromOffset(40,22)
_9.BackgroundColor3=_K
_9.BackgroundTransparency=0.85
_9.Font=Enum.Font.GothamBold
_9.TextSize=11
_9.TextColor3=_K
_9.Text="KEY"
_9.Parent=_bn
Instance.new("UICorner",_9).CornerRadius=UDim.new(0,7)
local _k=Instance.new("TextBox")
_k.Position=UDim2.fromOffset(58,0)
_k.Size=UDim2.new(1,-68,1,0)
_k.BackgroundTransparency=1
_k.Font=Enum.Font.GothamMedium
_k.TextSize=14
_k.TextColor3=_gB
_k.PlaceholderText="Cole sua key aqui"
_k.PlaceholderColor3=_gC
_k.Text=""
_k.ClearTextOnFocus=false
_k.TextXAlignment=Enum.TextXAlignment.Left
_k.Parent=_bn
_k.Focused:Connect(function()
_C:Create(_ce,TweenInfo.new(0.15),{Color=_gA,Transparency=0}):Play()
end)
_k.FocusLost:Connect(function()
_C:Create(_ce,TweenInfo.new(0.15),{Color=_K,Transparency=0.35}):Play()
end)
local _cw=true
local _bF=Instance.new("TextButton")
_bF.Position=UDim2.fromOffset(20,206)
_bF.Size=UDim2.fromOffset(150,24)
_bF.BackgroundTransparency=1
_bF.Text=""
_bF.Parent=_h
local _bG=Instance.new("Frame")
_bG.Position=UDim2.fromOffset(0,2)
_bG.Size=UDim2.fromOffset(38,20)
_bG.BackgroundColor3=_K
_bG.BorderSizePixel=0
_bG.Parent=_bF
Instance.new("UICorner",_bG).CornerRadius=UDim.new(1,0)
local _bP=Instance.new("Frame")
_bP.Position=UDim2.fromOffset(20,2)
_bP.Size=UDim2.fromOffset(16,16)
_bP.BackgroundColor3=_cd
_bP.BorderSizePixel=0
_bP.Parent=_bG
Instance.new("UICorner",_bP).CornerRadius=UDim.new(1,0)
local _bo=Instance.new("TextLabel")
_bo.Position=UDim2.fromOffset(46,0)
_bo.Size=UDim2.new(1,-46,1,0)
_bo.BackgroundTransparency=1
_bo.Font=Enum.Font.GothamMedium
_bo.TextSize=12
_bo.TextColor3=_cv
_bo.TextXAlignment=Enum.TextXAlignment.Left
_bo.Text="Lembrar minha key"
_bo.Parent=_bF
_bF.MouseButton1Click:Connect(function()
_cw=not _cw
_C:Create(_bG,TweenInfo.new(0.15),{
BackgroundColor3=_cw and _K or Color3.fromRGB(190,182,215),
}):Play()
_C:Create(_bP,TweenInfo.new(0.15),{
Position=_cw and UDim2.fromOffset(20,2)or UDim2.fromOffset(2,2),
}):Play()
end)
local _D=Instance.new("TextButton")
_D.AnchorPoint=Vector2.new(1,0)
_D.Position=UDim2.new(1,-20,0,206)
_D.Size=UDim2.fromOffset(110,24)
_D.BackgroundTransparency=1
_D.Font=Enum.Font.GothamBold
_D.TextSize=11
_D.TextColor3=_dd
_D.Text="Usar outra key"
_D.TextXAlignment=Enum.TextXAlignment.Right
_D.Visible=_gz
_D.Parent=_h
local _u=Instance.new("TextButton")
_u.Position=UDim2.fromOffset(20,240)
_u.Size=UDim2.new(1,-40,0,44)
_u.BackgroundColor3=_cd
_u.Text=""
_u.AutoButtonColor=false
_u.Parent=_h
Instance.new("UICorner",_u).CornerRadius=UDim.new(0,13)
local _eq=Instance.new("UIGradient")
_eq.Rotation=0
_eq.Color=ColorSequence.new(_K,_dd)
_eq.Parent=_u
local _er=Instance.new("UIScale")
_er.Parent=_u
local _bH=Instance.new("TextLabel")
_bH.Size=UDim2.fromScale(1,1)
_bH.BackgroundTransparency=1
_bH.Font=Enum.Font.GothamBold
_bH.TextSize=16
_bH.TextColor3=_cd
_bH.Text="ENTRAR"
_bH.Parent=_u
local _dk=Instance.new("UIStroke")
_dk.Color=Color3.fromRGB(80,20,150)
_dk.Thickness=1.2
_dk.Transparency=0.5
_dk.Parent=_bH
_u.MouseButton1Down:Connect(function()
_C:Create(_er,TweenInfo.new(0.08),{Scale=0.96}):Play()
end)
local function _gD()
_C:Create(_er,TweenInfo.new(0.12),{Scale=1}):Play()
end
_u.MouseButton1Up:Connect(_gD)
_u.MouseLeave:Connect(_gD)
local _L=Instance.new("TextLabel")
_L.Position=UDim2.fromOffset(0,292)
_L.Size=UDim2.new(1,0,0,18)
_L.BackgroundTransparency=1
_L.Font=Enum.Font.GothamMedium
_L.TextSize=12
_L.TextColor3=_cv
_L.Text=""
_L.Parent=_h
local _bI=Instance.new("TextLabel")
_bI.Position=UDim2.fromOffset(0,312)
_bI.Size=UDim2.new(1,0,0,14)
_bI.BackgroundTransparency=1
_bI.Font=Enum.Font.Gotham
_bI.TextSize=10
_bI.TextColor3=_gC
_bI.Text="feito por killua_ds22"
_bI.Parent=_h
local function _cf(_j4,_gE)
_L.Text=_j4
if _gE=="good"then
_L.TextColor3=_j1
elseif _gE=="bad"then
_L.TextColor3=_j2
else
_L.TextColor3=_cv
end
end
_C:Create(_bk,TweenInfo.new(0.3),{BackgroundTransparency=0.5}):Play()
_C:Create(_dg,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Scale=1}):Play()
_C:Create(_df,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Scale=1}):Play()
local _cx=nil
local _es=false
local _dl=false
local function _gF()
local _cy=_h.Position
for _,dx in ipairs({-9,9,-6,6,-3,3,0})do
_h.Position=UDim2.new(_cy.X.Scale,_cy.X.Offset+dx,_cy.Y.Scale,_cy.Y.Offset)
task.wait(0.035)
end
_h.Position=_cy
end
local function _et(_j5)
if _es or _cx~=nil then return end
_dl=false
local _cz=_gw(_k.Text)
if _cz==""then
_cf("Digite sua key","bad")
_gF()
return
end
if _gx(_cz)then
_es=true
_el=(_cz==_gv)
_gt=(_cz==_gu)or _el
if _cw then
if writefile then pcall(writefile,_cc,_cz)end
else
_gy()
end
_cf(_j5 and"Key salva aceita! Entrando..."or"Key correta! Carregando...","good")
task.wait(0.55)
_C:Create(_dg,TweenInfo.new(0.25,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Scale=0.9}):Play()
_C:Create(_df,TweenInfo.new(0.25,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Scale=0.9}):Play()
_C:Create(_bk,TweenInfo.new(0.25),{BackgroundTransparency=1}):Play()
task.wait(0.28)
_cx=true
else
_cf("Key invalida","bad")
_gF()
end
end
_u.MouseButton1Click:Connect(function()_et(false)end)
_k.FocusLost:Connect(function(_j6)
if _j6 then _et(false)end
end)
_U.MouseButton1Click:Connect(function()
if not _es then _cx=false end
end)
_D.MouseButton1Click:Connect(function()
_dl=false
_gy()
_k.Text=""
_D.Visible=false
_cf("Key salva removida. Digite a nova key","info")
end)
if _gz then
_k.Text=_em
_dl=true
_cf("Key salva encontrada. Entrando...","info")
task.delay(1.4,function()
if _dl then _et(true)end
end)
else
_cf("Cole sua key para continuar","info")
end
while _cx==nil do
task.wait(0.1)
end
pcall(function()_T:Destroy()end)
return _cx
end
local _j7,_gG=xpcall(_jX,_gs)
if not _j7 then
_gp("Tela de key: "..tostring(_gG))
return
end
if not _gG then
return
end
end
do
local _eu=nil
local function _j8()
local _j9=game:GetService("Players")
local _V=game:GetService("TweenService")
local _ka=game:GetService("CoreGui")
local lp=_j9.LocalPlayer
local _cA=Color3.fromRGB(170,70,255)
local _cB=Color3.fromRGB(255,255,255)
local _gH=Color3.fromRGB(190,170,225)
local _v=Instance.new("ScreenGui")
_v.Name="KilluaIntro"
_v.ResetOnSpawn=false
_v.IgnoreGuiInset=true
_v.DisplayOrder=1001
local _kb=pcall(function()
_v.Parent=lp:WaitForChild("PlayerGui")
end)
if not _kb or not _v.Parent then
_v.Parent=_ka
end
_eu=_v
local _bQ=Instance.new("Frame")
_bQ.Size=UDim2.fromScale(1,1)
_bQ.BackgroundColor3=Color3.fromRGB(8,4,16)
_bQ.BackgroundTransparency=1
_bQ.BorderSizePixel=0
_bQ.Parent=_v
local fx=Instance.new("Frame")
fx.Size=UDim2.fromScale(1,1)
fx.BackgroundTransparency=1
fx.BorderSizePixel=0
fx.ClipsDescendants=true
fx.Parent=_v
local _ev=true
local _bR=Instance.new("Frame")
_bR.Size=UDim2.fromScale(1,1)
_bR.BackgroundColor3=Color3.fromRGB(255,255,255)
_bR.BackgroundTransparency=1
_bR.BorderSizePixel=0
_bR.Parent=fx
local _kc=Color3.fromRGB(255,120,220)
local _gI={
_cA,_kc,_cB,Color3.fromRGB(200,170,255),Color3.fromRGB(140,90,255),
}
local function _ew()
local _ex=math.random()<0.35
local _gJ=_ex and math.random(9,20)or math.random(3,9)
local _gK=_gI[math.random(1,#_gI)]
local _gL=math.random()
local _gM=0.72+math.random()*0.4
local p=Instance.new("Frame")
p.AnchorPoint=Vector2.new(0.5,0.5)
p.Size=UDim2.fromOffset(_gJ,_gJ)
p.Position=UDim2.fromScale(_gL,_gM)
p.BackgroundColor3=_gK
p.BackgroundTransparency=_ex and 1 or 0.2
p.BorderSizePixel=0
p.Parent=fx
Instance.new("UICorner",p).CornerRadius=UDim.new(1,0)
local _ey=1.6+math.random()*1.4
local _gN={
Position=UDim2.fromScale(_gL+(math.random()-0.5)*0.14,_gM-0.55-math.random()*0.3),
}
if _ex then
local st=Instance.new("UIStroke")
st.Color=_gK
st.Thickness=1.5
st.Transparency=0.15
st.Parent=p
_V:Create(st,TweenInfo.new(_ey),{Transparency=1}):Play()
else
_gN.BackgroundTransparency=1
end
_V:Create(p,TweenInfo.new(_ey,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),_gN):Play()
task.delay(_ey+0.05,function()
p:Destroy()
end)
end
local function _kd(x0,y0,x1,y1,_gO)
local _ez={}
local function _gP(a,b,th,_ke,_kf)
local d=b-a
local f=Instance.new("Frame")
f.AnchorPoint=Vector2.new(0.5,0.5)
f.Position=UDim2.fromOffset((a.X+b.X)/2,(a.Y+b.Y)/2)
f.Size=UDim2.fromOffset(d.Magnitude+2,th)
f.Rotation=math.deg(math.atan2(d.Y,d.X))
f.BackgroundColor3=_ke
f.BackgroundTransparency=_kf
f.BorderSizePixel=0
f.Parent=fx
table.insert(_ez,f)
end
local function _gQ(a,b,_eA,_kg,th)
local _eB=a
for i=1,_eA do
local t=i/_eA
local pt=Vector2.new(a.X+(b.X-a.X)*t,a.Y+(b.Y-a.Y)*t)
if i<_eA then
pt=pt+Vector2.new((math.random()-0.5)*_kg,0)
end
_gP(_eB,pt,th*4,_cA,0.72)
_gP(_eB,pt,th,_cB,0)
_eB=pt
end
end
_gQ(Vector2.new(x0,y0),Vector2.new(x1,y1),9,80,_gO)
local bx=x0+(x1-x0)*0.45
local by=y0+(y1-y0)*0.45
local _kh=(math.random()<0.5)and-1 or 1
_gQ(Vector2.new(bx,by),Vector2.new(bx+_kh*90,by+110),4,40,_gO*0.6)
task.delay(0.1,function()
for _,f in ipairs(_ez)do
_V:Create(f,TweenInfo.new(0.22),{BackgroundTransparency=1}):Play()
end
end)
task.delay(0.4,function()
for _,f in ipairs(_ez)do
f:Destroy()
end
end)
end
local function _ki()
local _cC=fx.AbsoluteSize
if _cC.X<10 then
local _gR=workspace.CurrentCamera
_cC=_gR and _gR.ViewportSize or Vector2.new(800,400)
end
local x0=_cC.X*(0.15+math.random()*0.7)
local x1=_cC.X*0.5+(math.random()-0.5)*240
local y1=_cC.Y*0.5+(math.random()-0.5)*60
_kd(x0,-10,x1,y1,2.5)
_bR.BackgroundTransparency=0.82
_V:Create(_bR,TweenInfo.new(0.3),{BackgroundTransparency=1}):Play()
end
local function _kj()
task.spawn(function()
for _=1,26 do
_ew()
end
while _ev and _v.Parent do
_ew()
_ew()
task.wait(0.06)
end
end)
task.spawn(function()
for _,_kk in ipairs({0.5,0.8,0.85,0.8})do
task.wait(_kk)
if not(_ev and _v.Parent)then return end
_ki()
end
end)
end
local _ba=Instance.new("Frame")
_ba.AnchorPoint=Vector2.new(0.5,0.5)
_ba.Position=UDim2.fromScale(0.5,0.5)
_ba.Size=UDim2.fromOffset(340,170)
_ba.BackgroundTransparency=1
_ba.Parent=_v
local _cD=Instance.new("Frame")
_cD.Size=UDim2.fromScale(1,1)
_cD.BackgroundTransparency=1
_cD.Parent=_ba
Instance.new("UICorner",_cD).CornerRadius=UDim.new(0,18)
local _cg=Instance.new("UIStroke")
_cg.Color=_cA
_cg.Thickness=2.5
_cg.Transparency=1
_cg.Parent=_cD
local _M=Instance.new("TextLabel")
_M.Size=UDim2.new(1,0,0,50)
_M.Position=UDim2.fromOffset(0,18)
_M.BackgroundTransparency=1
_M.Font=Enum.Font.GothamBold
_M.TextSize=36
_M.TextColor3=_cB
_M.TextTransparency=1
_M.Text=""
_M.Parent=_ba
local _cE=Instance.new("UIStroke")
_cE.Color=_cA
_cE.Thickness=2.5
_cE.Transparency=1
_cE.Parent=_M
local _W=Instance.new("TextLabel")
_W.Size=UDim2.new(1,0,0,20)
_W.Position=UDim2.fromOffset(0,68)
_W.BackgroundTransparency=1
_W.Font=Enum.Font.GothamMedium
_W.TextSize=13
_W.TextColor3=_gH
_W.TextTransparency=1
_W.Text="P R I S O N   L I F E"
_W.Parent=_ba
local _X=Instance.new("Frame")
_X.AnchorPoint=Vector2.new(0.5,0)
_X.Position=UDim2.new(0.5,0,0,114)
_X.Size=UDim2.fromOffset(240,6)
_X.BackgroundColor3=Color3.fromRGB(40,20,70)
_X.BackgroundTransparency=1
_X.BorderSizePixel=0
_X.Parent=_ba
Instance.new("UICorner",_X).CornerRadius=UDim.new(1,0)
local _ch=Instance.new("UIStroke")
_ch.Color=_cA
_ch.Thickness=1.5
_ch.Transparency=1
_ch.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
_ch.Parent=_X
local _bJ=Instance.new("Frame")
_bJ.Size=UDim2.fromScale(0,1)
_bJ.BackgroundColor3=_cB
_bJ.BackgroundTransparency=1
_bJ.BorderSizePixel=0
_bJ.Parent=_X
Instance.new("UICorner",_bJ).CornerRadius=UDim.new(1,0)
local _E=Instance.new("TextLabel")
_E.Size=UDim2.new(1,0,0,18)
_E.Position=UDim2.fromOffset(0,128)
_E.BackgroundTransparency=1
_E.Font=Enum.Font.GothamMedium
_E.TextSize=12
_E.TextColor3=_gH
_E.TextTransparency=1
_E.Text="Iniciando..."
_E.Parent=_ba
local _gS={
{_cg,"Transparency",0},
{_M,"TextTransparency",0},
{_cE,"Transparency",0.35},
{_X,"BackgroundTransparency",0},
{_ch,"Transparency",0},
{_bJ,"BackgroundTransparency",0},
{_E,"TextTransparency",0},
}
local function _gT(_kl,_km,_kn)
for _,_eC in ipairs(_kl)do
local _ko=_kn and 1 or _eC[3]
_V:Create(_eC[1],TweenInfo.new(_km),{[_eC[2]]=_ko}):Play()
end
end
_V:Create(_bQ,TweenInfo.new(0.35),{BackgroundTransparency=0.2}):Play()
_gT(_gS,0.35,false)
_kj()
task.wait(0.4)
_V:Create(_cg,
TweenInfo.new(0.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut,-1,true),
{Thickness=4.5}):Play()
local _gU="KILLUA HUB"
for i=1,#_gU do
_M.Text=string.sub(_gU,1,i)
task.wait(0.07)
end
_V:Create(_W,TweenInfo.new(0.4),{TextTransparency=0}):Play()
_V:Create(_bJ,
TweenInfo.new(1.5,Enum.EasingStyle.Quad,Enum.EasingDirection.InOut),
{Size=UDim2.fromScale(1,1)}):Play()
for _,_kp in ipairs({"Carregando modulos...","Preparando menu...","Quase la..."})do
_E.Text=_kp
task.wait(0.55)
end
_E.Text="Pronto!"
_E.TextColor3=_cB
task.wait(0.35)
_ev=false
_gT(_gS,0.5,true)
_V:Create(_W,TweenInfo.new(0.5),{TextTransparency=1}):Play()
_V:Create(_bQ,TweenInfo.new(0.5),{BackgroundTransparency=1}):Play()
task.wait(0.6)
_v:Destroy()
end
local _gV=false
task.spawn(function()
pcall(_j8)
_gV=true
end)
local t0=os.clock()
while not _gV and os.clock()-t0<6 do
task.wait(0.05)
end
if _eu then
pcall(function()_eu:Destroy()end)
end
end
local _nn,_no=xpcall(function()
local _Y=game:GetService("Players")
local _Z=game:GetService("RunService")
local _F=game:GetService("UserInputService")
local _cF=game:GetService("TweenService")
local _kq=game:GetService("CoreGui")
local _b=_Y.LocalPlayer
local _gW=workspace.CurrentCamera
local _bp=(getgenv and getgenv())or _G
if _bp.KilluaHubCleanup then
pcall(_bp.KilluaHubCleanup)
end
local _cG={}
_bp.KilluaAimToken=_cG
local _a={
ESP=false,
ESPLine=false,
ESPBox=false,
ESPName=false,
Aimbot=false,
Autoshoot=false,
Fly=false,
FlySpeed=25,
FlyMin=5,
FlyMax=50,
FlyStep=5,
AutoReload=false,
InfJump=false,
Noclip=false,
Speed=false,
SpeedValue=32,
MinSpeed=16,
MaxSpeed=120,
SpeedStep=4,
SwapWeapons=false,
SwapDelay=0.25,
SwapSelected={},
FOV=120,
MinFOV=30,
MaxFOV=400,
Step=10,
Smoothing=0,
AimDist=150,
AimDistMin=25,
AimDistMax=1000,
AimDistStep=25,
TargetPart="Head",
AimMode="FOV",
Predict=true,
Lead=0.06,
TeamCheck=true,
WallCheck=true,
IgnoreDowned=true,
FriendCheck=true,
ForceFieldCheck=true,
HostileCheck=false,
TrespassCheck=false,
TargetTeams={Inmates=false,Guards=true,Criminals=true},
TargetOnPlayer={},
IgnoreTargets={},
HitChance=100,
Method="Raycast",
FOVEnabled=true,
FOVThickness=2,
}
local _eD={}
local _bq={}
local function _d(_gX)
table.insert(_eD,_gX)
return _gX
end
local _q=Instance.new("ScreenGui")
_q.Name="KilluaHub"
_q.ResetOnSpawn=false
_q.IgnoreGuiInset=true
_q.DisplayOrder=999
local _kr=pcall(function()
_q.Parent=_b:WaitForChild("PlayerGui")
end)
if not _kr or not _q.Parent then
_q.Parent=_kq
end
local _N=Instance.new("Frame")
_N.Name="FOV"
_N.AnchorPoint=Vector2.new(0.5,0.5)
_N.Position=UDim2.fromScale(0.5,0.5)
_N.Size=UDim2.fromOffset(_a.FOV*2,_a.FOV*2)
_N.BackgroundTransparency=1
_N.Visible=false
_N.Parent=_q
local _gY=Instance.new("UICorner")
_gY.CornerRadius=UDim.new(1,0)
_gY.Parent=_N
local _bS=Instance.new("UIStroke")
_bS.Color=Color3.fromRGB(0,255,80)
_bS.Thickness=2
_bS.Parent=_N
local function _eE()
_N.Size=UDim2.fromOffset(_a.FOV*2,_a.FOV*2)
end
local function _gZ()
if _F:GetLastInputType()==Enum.UserInputType.Touch then
local vp=workspace.CurrentCamera.ViewportSize
return Vector2.new(vp.X/2,vp.Y/2)
end
return _F:GetMouseLocation()
end
local function _br(_g0)
local _dm=_bq[_g0]
if _dm then
pcall(function()_dm.box:Destroy()end)
pcall(function()_dm.name:Destroy()end)
pcall(function()_dm.line:Destroy()end)
_bq[_g0]=nil
end
end
local function _g1(_bs)
if _bs==_b then return end
local _cH=_bs.Character
if not _cH then return end
local _eF=_cH:FindFirstChild("HumanoidRootPart")
local _g2=_cH:FindFirstChild("Head")
if not _eF or not _g2 then return end
local _cI=_cH:FindFirstChildOfClass("Humanoid")
if _cI and _cI.Health<=0 then
_br(_bs)
return
end
_br(_bs)
local _dn=_bs.TeamColor.Color
local _bK=Instance.new("BillboardGui")
_bK.Size=UDim2.new(4,0,5.6,0)
_bK.AlwaysOnTop=true
_bK.MaxDistance=1500
_bK.Adornee=_eF
_bK.Enabled=_a.ESP and _a.ESPBox
_bK.Parent=_q
local _cJ=Instance.new("Frame")
_cJ.Size=UDim2.fromScale(1,1)
_cJ.BackgroundTransparency=1
_cJ.BorderSizePixel=0
_cJ.Parent=_bK
local _do=Instance.new("UIStroke")
_do.Color=_dn
_do.Thickness=1.5
_do.Parent=_cJ
local _bt=Instance.new("BillboardGui")
_bt.Size=UDim2.fromOffset(90,14)
_bt.StudsOffset=Vector3.new(0,2.2,0)
_bt.AlwaysOnTop=true
_bt.MaxDistance=800
_bt.Adornee=_g2
_bt.Enabled=_a.ESP and _a.ESPName
_bt.Parent=_q
local _bu=Instance.new("TextLabel")
_bu.Size=UDim2.fromScale(1,1)
_bu.BackgroundTransparency=1
_bu.Font=Enum.Font.GothamBold
_bu.TextSize=8
_bu.TextColor3=_dn
_bu.TextStrokeTransparency=0.5
_bu.Text=_bs.Name
_bu.Parent=_bt
local _bT=Instance.new("Frame")
_bT.AnchorPoint=Vector2.new(0.5,0.5)
_bT.BackgroundColor3=_dn
_bT.BorderSizePixel=0
_bT.Size=UDim2.fromOffset(0,1.5)
_bT.Visible=false
_bT.Parent=_q
_bq[_bs]={
char=_cH,
root=_eF,
hum=_cI,
color=_dn,
text=_bs.Name,
box=_bK,
boxStroke=_do,
name=_bt,
label=_bu,
line=_bT,
}
if _cI then
_cI.Died:Connect(function()
_br(_bs)
end)
end
end
local function _g3()
if not _a.ESP then return end
for _g4 in pairs(_bq)do
if not _g4.Parent then _br(_g4)end
end
for _,_cK in ipairs(_Y:GetPlayers())do
if _cK~=_b then
local _eG=_bq[_cK]
local _eH=_cK.Character
if _eH and(not _eG or _eG.char~=_eH)then
_g1(_cK)
elseif not _eH and _eG then
_br(_cK)
end
end
end
end
local function _g5()
for _ks in pairs(_bq)do
_br(_ks)
end
end
local function _dp()
for _,_eI in pairs(_bq)do
_eI.box.Enabled=_a.ESP and _a.ESPBox
_eI.name.Enabled=_a.ESP and _a.ESPName
if not(_a.ESP and _a.ESPLine)then
_eI.line.Visible=false
end
end
end
local function _g6(_ci)
if _ci==_b then return end
_d(_ci.CharacterAdded:Connect(function(_eJ)
task.spawn(function()
if not _eJ:WaitForChild("HumanoidRootPart",5)then return end
if not _eJ:WaitForChild("Head",5)then return end
if _a.ESP and _ci.Character==_eJ then
_g1(_ci)
end
end)
end))
_d(_ci.CharacterRemoving:Connect(function()
_br(_ci)
end))
end
for _,_kt in ipairs(_Y:GetPlayers())do
_g6(_kt)
end
_d(_Y.PlayerAdded:Connect(_g6))
_d(_Y.PlayerRemoving:Connect(_br))
local _dq,_dr=0,0
_d(_Z.Heartbeat:Connect(function(dt)
if not _a.ESP then return end
_dr=_dr+dt
if _dr>=2 then
_dr=0
_g3()
end
_dq=_dq+dt
if _dq<0.5 then return end
_dq=0
local _g7=_b.Character
local _g8=_g7 and _g7:FindFirstChild("HumanoidRootPart")
for _eK,_w in pairs(_bq)do
local _g9=_w.hum
if _g9 and _g9.Health<=0 then
_br(_eK)
else
local _cL=_eK.TeamColor.Color
if _cL~=_w.color then
_w.color=_cL
_w.label.TextColor3=_cL
_w.boxStroke.Color=_cL
_w.line.BackgroundColor3=_cL
end
if _a.ESPName and _g8 and _w.root.Parent then
local _cj=_w.hum
if not _cj or not _cj.Parent then
_cj=_w.char:FindFirstChildOfClass("Humanoid")
_w.hum=_cj
end
if _cj then
local _ku=math.floor((_w.root.Position-_g8.Position).Magnitude)
local _eL=string.format("%s [%dm] %d HP",_eK.Name,_ku,math.floor(_cj.Health))
if _eL~=_w.text then
_w.text=_eL
_w.label.Text=_eL
end
end
end
end
end
end))
_d(_Z.RenderStepped:Connect(function()
if not(_a.ESP and _a.ESPLine)then return end
local _eM=workspace.CurrentCamera
if not _eM then return end
local vp=_eM.ViewportSize
local _ha=Vector2.new(vp.X/2,vp.Y)
for _,_ck in pairs(_bq)do
local _hb=_ck.root
local _eN=false
if _hb.Parent then
local _eO=_eM:WorldToViewportPoint(_hb.Position)
if _eO.Z>0 then
local _hc=Vector2.new(_eO.X,_eO.Y)
local _eP=_hc-_ha
local _hd=(_hc+_ha)/2
_ck.line.Size=UDim2.fromOffset(_eP.Magnitude,1.5)
_ck.line.Position=UDim2.fromOffset(_hd.X,_hd.Y)
_ck.line.Rotation=math.deg(math.atan2(_eP.Y,_eP.X))
_eN=true
end
end
if _ck.line.Visible~=_eN then
_ck.line.Visible=_eN
end
end
end))
local _o=nil
local _bL=nil
local _kv=1.5
local _eQ=false
local function _eR(_kw,_kx,_ky)
_eQ=true
local ok,_kz=pcall(workspace.Raycast,workspace,_kw,_kx,_ky)
_eQ=false
if ok then return _kz end
return nil
end
local function _he(_kA)
pcall(function()
game:GetService("StarterGui"):SetCore("SendNotification",{
Title="Killua Hub",
Text=_kA,
Duration=7,
})
end)
end
local _eS=RaycastParams.new()
_eS.FilterType=Enum.RaycastFilterType.Exclude
local function _kB(_np,_eT)
if not _eT then return false end
local _hf=_eT:FindFirstChild("HumanoidRootPart")
local _eU=_b.Character
local _hg=_eU and _eU:FindFirstChild("HumanoidRootPart")
if not _hf or not _hg then return false end
local _hh=_hf.Position
local _kC=_hg.Position-_hh
_eS.FilterDescendantsInstances={_eU,_eT}
local _kD=_eR(_hh,_kC,_eS)
return _kD==nil
end
local function _hi(_kE,_kF)
local n=string.lower(_kF.Name)
for _,_kG in ipairs(_kE)do
if string.lower(_kG)==n then return true end
end
return false
end
local _eV={}
local function _kH(_ds)
local _hj=_eV[_ds.UserId]
if _hj~=nil then return _hj end
local ok,_kI=pcall(function()return _b:IsFriendsWith(_ds.UserId)end)
_eV[_ds.UserId]=ok and _kI or false
return _eV[_ds.UserId]
end
local function _kJ(_0)
if not _0 or _0==_b then return false end
local _cl=_0.Character
if not _cl then return false end
local _dt=_cl:FindFirstChildOfClass("Humanoid")
local _kK=_cl:FindFirstChild("HumanoidRootPart")
if not _dt or _dt.Health<=0 or not _kK then return false end
if _a.FriendCheck and _kH(_0)then return false end
if _a.TeamCheck and _0.Team~=nil and _0.Team==_b.Team then
return false
end
if#_a.IgnoreTargets>0 and _hi(_a.IgnoreTargets,_0)then
return false
end
if _0.Team~=nil and _a.TargetTeams[_0.Team.Name]==false then
return false
end
if _a.HostileCheck or _a.TrespassCheck then
local _hk=_b.Team and _b.Team.Name
local _kL=_0.Team and _0.Team.Name
if(_hk=="Guards"or _hk=="Criminals")and _kL=="Inmates"then
local _hl=_cl:GetAttribute("Hostile")
local _hm=_cl:GetAttribute("Trespassing")
if _a.HostileCheck and _a.TrespassCheck then
if not _hl and not _hm then return false end
elseif _a.HostileCheck then
if not _hl then return false end
elseif _a.TrespassCheck then
if not _hm then return false end
end
end
end
if _a.ForceFieldCheck and _cl:FindFirstChildOfClass("ForceField")then
return false
end
if _a.IgnoreDowned then
local st=_dt:GetState()
if _dt.PlatformStand
or st==Enum.HumanoidStateType.FallingDown
or st==Enum.HumanoidStateType.Ragdoll
or st==Enum.HumanoidStateType.Physics then
return false
end
end
return true
end
local _hn={"Head","Torso","Left Arm","Right Arm","Left Leg","Right Leg","HumanoidRootPart"}
local _ho="HumanoidRootPart"
task.spawn(function()
while _bp.KilluaAimToken==_cG do
if _a.TargetPart=="Random"then
_ho=_hn[math.random(1,#_hn)]
end
task.wait(0.5)
end
end)
local function _kM(_eW)
local _hp=_a.TargetPart=="Random"and _ho or _a.TargetPart
return _eW:FindFirstChild(_hp)
or(_hp=="Torso"and _eW:FindFirstChild("UpperTorso"))
or _eW:FindFirstChild("HumanoidRootPart")
end
local function _hq(_kN,_kO)
local sp,on=_gW:WorldToViewportPoint(_kN.Position)
return on,(Vector2.new(sp.X,sp.Y)-_kO).Magnitude
end
local function _kP()
local _hr=_b.Character and _b.Character:FindFirstChild("HumanoidRootPart")
if not _hr then return nil end
_gW=workspace.CurrentCamera
local _hs=_gZ()
local _ht=#_a.TargetOnPlayer>0
local _hu,_hv=nil,math.huge
for _,_eX in ipairs(_Y:GetPlayers())do
if(not _ht or _hi(_a.TargetOnPlayer,_eX))and _kJ(_eX)then
local _hw=_eX.Character
local _cm=_kM(_hw)
if _cm then
local _eY=(_cm.Position-_hr.Position).Magnitude
if _eY<=_a.AimDist then
local _cn=nil
if _ht then
local on,d=_hq(_cm,_hs)
if on then _cn=d end
elseif _a.AimMode=="Distance"then
_cn=_eY
else
local on,d=_hq(_cm,_hs)
if on and d<=_a.FOV then _cn=_eY end
end
if _cn and _cn<_hv then
if not _a.WallCheck or _kB(_cm,_hw)then
_hu,_hv=_cm,_cn
end
end
end
end
end
end
return _hu
end
task.spawn(function()
while _bp.KilluaAimToken==_cG do
if _a.Aimbot then
local ok,_kQ=pcall(_kP)
_o=ok and _kQ or nil
else
_o=nil
end
task.wait(0.1)
end
end)
_d(_Z.RenderStepped:Connect(function(dt)
_N.Visible=_a.Aimbot and _a.FOVEnabled
if _a.Aimbot then
local c=_gZ()
_N.Position=UDim2.fromOffset(c.X,c.Y)
end
if _a.Aimbot and _o and _o.Parent then
local _du=_o.Position
if _a.Predict then
local _hx=_o.Parent:FindFirstChild("HumanoidRootPart")
if _hx then
_du=_du+_hx.AssemblyLinearVelocity*_a.Lead
end
end
if not _bL then
_bL=_du
else
local _hy=_a.Smoothing*_kv
local _hz=1
if _hy>0.0001 then
_hz=1-math.exp(-dt/_hy)
end
_bL=_bL:Lerp(_du,_hz)
end
else
_bL=nil
end
end))
local function _kR(_kS)
return math.random()*100<=_kS
end
local function _kT(_kU,_eZ,_dv)
if typeof(_dv)~="Instance"or not _dv.Parent then
return _eZ
end
local _e0=_eZ.Magnitude
if _e0==0 then _e0=1000 end
local _e1=_dv.Size
local _e2=Vector3.new(
(math.random()-0.5)*(_e1.X+2)*0.2,
(math.random()-0.5)*(_e1.Y+2)*0.2,
(math.random()-0.5)*(_e1.Z+2)*0.2
)
if _e2.Magnitude==0 then
_e2=Vector3.new(0.1,0.1,0.1)
end
local _kV=_bL or _dv.Position
local _hA=(_kV+_e2)-_kU
local _hB=_hA.Magnitude
if _hB==0 then
return _eZ
end
return _hA.Unit*math.max(_e0,_hB)
end
local function _hC(_kW,_kX)
if _o and _o.Parent then
return _kT(_kW,_kX,_o)
end
return nil
end
local function _kY(_cM,_e3)
if _cM=="FindPartOnRayWithIgnoreList"or _cM=="FindPartOnRayWithWhitelist"
or _cM=="FindPartOnRay"or _cM=="findPartOnRay"then
local _e4=_e3[2]
if typeof(_e4)=="Ray"then
return _e4.Origin,_e4.Direction
end
elseif _cM=="Raycast"then
local o,d=_e3[2],_e3[3]
if typeof(o)=="Vector3"and typeof(d)=="Vector3"then
return o,d
end
end
return nil,nil
end
local function _kZ(_bU,_dw,_dx,_hD)
local _hE=_b.Character
if not _hE then return false end
local _hF=workspace.CurrentCamera
local _k0=_hD and _hD.Magnitude or 0
if _dx and(_dx-_hF.CFrame.Position).Magnitude<=2 then
if _k0<30 then
return false
end
end
local _co=nil
if _dw=="Raycast"then
local _hG=_bU[4]
if typeof(_hG)=="RaycastParams"then
_co=_hG.FilterDescendantsInstances
end
elseif _dw=="FindPartOnRayWithIgnoreList"then
if typeof(_bU[3])=="table"then _co=_bU[3]end
elseif _dw=="FindPartOnRay"or _dw=="findPartOnRay"then
if typeof(_bU[3])=="table"then
_co=_bU[3]
elseif typeof(_bU[4])=="table"then
_co=_bU[4]
end
end
if _co then
for _,_k1 in next,_co do
if _k1==_hE then
return true
end
end
end
if _dx and(_dx-_hF.CFrame.Position).Magnitude<=2 then
return true
end
return false
end
local _cp
local _hH=(newcclosure or function(f)return f end)(function(...)
local _dy=getnamecallmethod()
local self=...
if _eQ or _bp.KilluaAimToken~=_cG or not _a.Aimbot
or self~=workspace or(checkcaller and checkcaller())then
return _cp(...)
end
if string.lower(_dy)~=string.lower(_a.Method)then
return _cp(...)
end
local _cq=table.pack(...)
local _dz,_e5=_kY(_dy,_cq)
if _dz and _e5 and _kZ(_cq,_dy,_dz,_e5)
and _kR(_a.HitChance)then
local _e6=_hC(_dz,_e5)
if _e6 then
if _dy=="Raycast"then
_cq[3]=_e6
else
_cq[2]=Ray.new(_dz,_e6)
end
end
end
return _cp(table.unpack(_cq,1,_cq.n))
end)
local _hI=false
if getnamecallmethod then
pcall(function()
if hookmetamethod then
_cp=hookmetamethod(game,"__namecall",_hH)
elseif getrawmetatable and setreadonly then
local mt=getrawmetatable(game)
_cp=mt.__namecall
setreadonly(mt,false)
mt.__namecall=_hH
setreadonly(mt,true)
end
end)
_hI=_cp~=nil
end
if not _hI then
_he("Este executor nao suporta o hook do Silent Aim. O Autoshoot ainda mira sozinho.")
end
local _dA=game:GetService("ReplicatedStorage")
local _dB=nil
local _cN=nil
task.spawn(function()
pcall(function()
local _hJ=_dA:WaitForChild("GunRemotes",10)
_dB=_hJ and _hJ:WaitForChild("ShootEvent",10)
end)
pcall(function()
local _hK=_dA:WaitForChild("SharedModules",10)
local _hL=_hK and _hK:WaitForChild("GunTracers",10)
if _hL then
_cN=require(_hL)
end
end)
end)
local function _hM()
local _hN=_b.Character
if not _hN then return nil end
for _,_hO in ipairs(_hN:GetChildren())do
if _hO:IsA("Tool")then
return _hO
end
end
return nil
end
local _dC=RaycastParams.new()
_dC.FilterType=Enum.RaycastFilterType.Exclude
pcall(function()_dC.CollisionGroup="ClientBullet"end)
local _hP={}
local function _e7(_e8,_e9)
pcall(function()
local _k2=_b.PlayerGui.Home.hud.BottomRightFrame.GunFrame
local _fa=_k2:FindFirstChild("BulletsLabel")
if not _fa then return end
if _e8:GetAttribute("Behavior")=="Sniper"then
local _k3=_e8:GetAttribute("StoredAmmo")or 0
_fa.Text=_e9.." | ".._k3
else
local _k4=_e8:GetAttribute("MaxAmmo")or _e9
_fa.Text=_e9.."/".._k4
end
end)
end
local function _k5(_hQ,_fb,_k6,_k7)
local _fc=math.random()
local _hR=_hQ:GetAttribute("Behavior")
if _hR=="Sniper"or _hR=="Shotgun"then
_fc=math.sqrt(_fc)
end
local _k8=_hQ:GetAttribute("Range")or 1000
local _k9=CFrame.new(_fb,_k6)
local _la=360-720*math.random()
local _hS=(_k9*CFrame.Angles(0,0,math.rad(_la))
*CFrame.Angles(0,_fc*_k7,0)).LookVector*_k8
local _dD=_eR(_fb,_hS,_dC)
local _lb=_dD and _dD.Instance or nil
local _lc=_dD and _dD.Position or(_fb+_hS)
return _lb,_lc
end
local function _ld(_1)
if not _1 or not _dB then return end
if not _o or not _o.Parent then return end
local _hT=_1:GetAttribute("Behavior")
local _le=_1:GetAttribute("Local_ReloadSession")or 0
local _hU=_1:GetAttribute("Local_CurrentAmmo")or 0
if _le~=0 then return end
if _hU<=0 then return end
local _fd=_b.Character
local _hV=_fd and _fd:FindFirstChild("Head")
if not _hV then return end
local _cr=_hV.Position
_dC.FilterDescendantsInstances={_fd}
local _fe=_o.Position
local _hW=_hC(_cr,_fe-_cr)
if _hW then
_fe=_cr+_hW
end
local _lf=_1:GetAttribute("ProjectileCount")or 1
local _lg=_1:GetAttribute("SpreadRadius")or 0
local _hX=_1:FindFirstChild("Muzzle")
local _ff=_hX and _hX.Position or _cr
local _hY={}
for _=1,_lf do
local _lh,_dE=_k5(_1,_cr,_fe,_lg)
table.insert(_hY,{_cr,_dE,_lh})
if _cN then
pcall(function()
if _hT=="Sniper"then
_cN.createSniper(_ff,_dE)
elseif _hT=="Taser"then
_cN.createTaser(_ff,_dE)
else
_cN.createBullet(_ff,_dE)
end
end)
end
end
pcall(function()_dB:FireServer(_hY)end)
local _hZ=_hU-1
_1:SetAttribute("Local_CurrentAmmo",_hZ)
_e7(_1,_hZ)
pcall(function()
local _dF=_1:FindFirstChild("Handle")
if not _dF then return end
local _h0=_dF:FindFirstChild("ShootSound")
if _h0 then
local _fg=_h0:Clone()
_fg.Parent=_dF
_fg:Play()
game:GetService("Debris"):AddItem(_fg,5)
end
local _dG=_dF:FindFirstChild("Flare")
if _dG then
_dG.Enabled=true
task.delay(0.05,function()
if _dG then _dG.Enabled=false end
end)
end
end)
end
_d(_Z.Heartbeat:Connect(function()
if not _dB then return end
if not _a.Aimbot or not _a.Autoshoot then return end
if not _o or not _o.Parent then return end
local _h1=_b.Character
local _h2=_h1 and _h1:FindFirstChildOfClass("Humanoid")
if not _h2 or _h2.Health<=0 then return end
local _bV=_hM()
if not _bV then return end
local _dH=_bV:GetAttribute("FireRate")or 0.1
if not _bV:GetAttribute("AutoFire")then
_dH=_dH*1.5
end
if _bV.Name=="Remington 870"then
_dH=0.45
end
local _li=_hP[_bV.Name]or 0
if(tick()-_li)<_dH then return end
_hP[_bV.Name]=tick()
_ld(_bV)
end))
local _lj={"AK-47","Remington 870","M9","M700","M4A1","FAL","MP5","Revolver"}
local _fh=nil
task.spawn(function()
pcall(function()
local _h3=_dA:WaitForChild("GunRemotes",10)
_fh=_h3 and _h3:WaitForChild("FuncReload",10)
end)
end)
local _fi={}
local function _lk(_l)
if not _l or not _fh then return end
if _fi[_l]then return end
local _ll=_l:GetAttribute("Local_ReloadSession")or 0
if _ll~=0 then return end
local _h4=_l:GetAttribute("Behavior")
local _h5=_l:GetAttribute("StoredAmmo")
if _h4=="Sniper"and _h5 and _h5<=0 then
return
end
_fi[_l]=true
local _lm=_l:GetAttribute("ReloadTime")or 1
local _h6=tick()
_l:SetAttribute("Local_ReloadSession",_h6)
task.spawn(function()
pcall(function()_fh:InvokeServer()end)
end)
task.delay(_lm,function()
if _l:GetAttribute("Local_ReloadSession")==_h6 then
if _h4=="Sniper"then
local _ln=_l:GetAttribute("Local_CurrentAmmo")or 0
local _lo=_l:GetAttribute("MaxAmmo")or 1
if _ln<_lo then
_l:SetAttribute("Local_CurrentAmmo",1)
_e7(_l,1)
end
else
local _h7=_l:GetAttribute("MaxAmmo")or 0
_l:SetAttribute("Local_CurrentAmmo",_h7)
_e7(_l,_h7)
end
_l:SetAttribute("Local_ReloadSession",0)
end
_fi[_l]=nil
end)
end
_d(_Z.Heartbeat:Connect(function()
if not _a.AutoReload then return end
local _cO=_hM()
if not _cO then return end
if not table.find(_lj,_cO.Name)then return end
local _lp=_cO:GetAttribute("Local_CurrentAmmo")or 0
local _lq=_cO:GetAttribute("Local_ReloadSession")or 0
if _lp>0 or _lq~=0 then return end
_lk(_cO)
end))
local _dI=false
local _fj=Color3.fromRGB(255,255,0)
local _h8=function()end
task.spawn(function()
pcall(function()
local _h9=_dA:WaitForChild("SharedModules",10)
local _ia=_h9 and _h9:WaitForChild("GunTracers",10)
if not _ia then return end
local _bv=require(_ia)
local _lr=game:GetService("Debris")
local _ls=TweenInfo.new(0.8,Enum.EasingStyle.Quad,Enum.EasingDirection.In)
local _lt=TweenInfo.new(2.8,Enum.EasingStyle.Quad,Enum.EasingDirection.In)
local _ib=_bv.createTaser
local _ic=_bv.createSniper
local _id=_bv.createBullet
local function _fk(p1,p2,_ie,_lu,_dJ,_lv)
local _lw=(p1-p2).Magnitude
local _x=Instance.new("Part")
_x.Name="RayPart"
_x.Material=Enum.Material.Neon
_x.Anchored=true
_x.Transparency=0.5
_x.Size=Vector3.new(_ie,_ie,_lw)
_x.CFrame=CFrame.new((p1+p2)/2,p2)
_x.CanCollide=false
_x.CanQuery=false
_x.CanTouch=false
_x.Color=_fj
_lr:AddItem(_x,_lu)
if _lv then
local _bW=Instance.new("SurfaceLight")
_bW.Color=_fj
_bW.Range=7
_bW.Face=Enum.NormalId.Bottom
_bW.Brightness=5
_bW.Angle=180
_bW.Parent=_x
if _dJ then
_cF:Create(_bW,_dJ,{Brightness=0}):Play()
end
end
if _dJ then
_cF:Create(_x,_dJ,{Transparency=1}):Play()
end
_x.Parent=workspace.CurrentCamera
end
_bv.createTaser=function(a,b,...)
if not _dI then return _ib(a,b,...)end
_fk(a,b,0.2,2,_ls,true)
end
_bv.createSniper=function(a,b,...)
if not _dI then return _ic(a,b,...)end
_fk(a,b,0.17,4,_lt,false)
end
_bv.createBullet=function(a,b,...)
if not _dI then return _id(a,b,...)end
_fk(a,b,0.1,0.05,nil,false)
end
_h8=function()
_bv.createTaser=_ib
_bv.createSniper=_ic
_bv.createBullet=_id
end
end)
end)
local _dK={}
local _cs={}
local _fl=OverlapParams.new()
_fl.FilterType=Enum.RaycastFilterType.Exclude
local _fm=RaycastParams.new()
_fm.FilterType=Enum.RaycastFilterType.Exclude
local function _lx(p)
local cf,_fn=p.CFrame,p.Size
local r=(math.abs(cf.RightVector.Y)*_fn.X
+math.abs(cf.UpVector.Y)*_fn.Y
+math.abs(cf.LookVector.Y)*_fn.Z)/2
return cf.Position.Y-r,cf.Position.Y+r
end
local function _ly(_lz,_lA)
local _if={_lA}
for _=1,5 do
_fm.FilterDescendantsInstances=_if
local _ig=_eR(_lz,Vector3.new(0,-14,0),_fm)
if not _ig then return nil end
local _dL=_ig.Instance
if _dL.CanCollide or _cs[_dL]then
return _dL
end
table.insert(_if,_dL)
end
return nil
end
local _lB={
Vector3.new(0,0,0),
Vector3.new(1.8,0,0),Vector3.new(-1.8,0,0),
Vector3.new(0,0,1.8),Vector3.new(0,0,-1.8),
}
local function _lC()
local _ct=_b.Character
if not _ct then return end
local _ih=_ct:FindFirstChild("HumanoidRootPart")
local _dM=_ct:FindFirstChildOfClass("Humanoid")
for _,_cP in ipairs(_ct:GetDescendants())do
if _cP:IsA("BasePart")then
if _dK[_cP]==nil then
_dK[_cP]=_cP.CanCollide
end
_cP.CanCollide=false
end
end
if not _ih then return end
local _cQ=_ih.Position
local _ii={}
local _dN={}
for _,_lD in ipairs(_lB)do
table.insert(_dN,_cQ+_lD)
end
if _dM and _dM.MoveDirection.Magnitude>0 then
table.insert(_dN,_cQ+_dM.MoveDirection*3)
table.insert(_dN,_cQ+_dM.MoveDirection*6)
end
for _,_lE in ipairs(_dN)do
local _cR=_ly(_lE,_ct)
if _cR then
_ii[_cR]=true
if _cs[_cR]then
_cs[_cR]=nil
pcall(function()_cR.CanCollide=true end)
end
end
end
_fl.FilterDescendantsInstances={_ct}
local ok,_ij=pcall(function()
return workspace:GetPartBoundsInRadius(_cQ,7,_fl)
end)
if not ok or not _ij then return end
local _ik=_cQ.Y
for _,p in ipairs(_ij)do
if p.CanCollide and not _ii[p]and not p:IsA("Terrain")then
local _il=p.Parent
local _lF=_il and _il:FindFirstChildOfClass("Humanoid")
if not _lF then
local _lG,_lH=_lx(p)
if _lH>_ik-1.5 and _lG<_ik+3 then
_cs[p]=true
p.CanCollide=false
end
end
end
end
end
local function _im()
for _fo,_lI in pairs(_dK)do
if _fo and _fo.Parent then
pcall(function()_fo.CanCollide=_lI end)
end
end
_dK={}
for _fp in pairs(_cs)do
if _fp and _fp.Parent then
pcall(function()_fp.CanCollide=true end)
end
end
_cs={}
end
_d(_Z.Stepped:Connect(function()
if _a.Noclip then _lC()end
end))
_d(_Z.Heartbeat:Connect(function()
if not _a.Noclip then return end
local _in=_b.Character
if not _in then return end
for _,_fq in ipairs(_in:GetDescendants())do
if _fq:IsA("BasePart")and _fq.CanCollide then
_fq.CanCollide=false
end
end
end))
_d(_F.JumpRequest:Connect(function()
if not _a.InfJump then return end
local _io=_b.Character
local _fr=_io and _io:FindFirstChildOfClass("Humanoid")
if _fr and _fr.Health>0 then
_fr:ChangeState(Enum.HumanoidStateType.Jumping)
end
end))
local _dO=0
local _dP=0
local function _ip()
local _dQ={}
local _iq=_b:FindFirstChildOfClass("Backpack")
if _iq then
for _,t in ipairs(_iq:GetChildren())do
if t:IsA("Tool")then table.insert(_dQ,t)end
end
end
local _ir=_b.Character
if _ir then
for _,t in ipairs(_ir:GetChildren())do
if t:IsA("Tool")then table.insert(_dQ,t)end
end
end
table.sort(_dQ,function(a,b)return a.Name<b.Name end)
return _dQ
end
_d(_Z.Heartbeat:Connect(function(dt)
if not _a.SwapWeapons then return end
_dO=_dO+dt
if _dO<_a.SwapDelay then return end
_dO=0
local _is=_b.Character
local _fs=_is and _is:FindFirstChildOfClass("Humanoid")
if not _fs or _fs.Health<=0 then return end
local _cS=_ip()
if next(_a.SwapSelected)~=nil then
local _it={}
for _,t in ipairs(_cS)do
if _a.SwapSelected[t.Name]then table.insert(_it,t)end
end
_cS=_it
end
if#_cS==0 then return end
_dP=(_dP%#_cS)+1
pcall(function()_fs:EquipTool(_cS[_dP])end)
end))
local _iu=16
local function _bX()
local _iv=_b.Character
return _iv and _iv:FindFirstChildOfClass("Humanoid")
end
local function _iw()
local _ix=_bX()
if _ix then _ix.WalkSpeed=_iu end
end
_d(_Z.Heartbeat:Connect(function()
if not _a.Speed then return end
local _dR=_bX()
if _dR and _dR.Health>0 and _dR.WalkSpeed~=_a.SpeedValue then
_dR.WalkSpeed=_a.SpeedValue
end
end))
local _2,_bb=nil,nil
local function _ft()
if _2 then _2:Destroy()_2=nil end
if _bb then _bb:Destroy()_bb=nil end
local _iy=_bX()
if _iy then _iy.PlatformStand=false end
end
local function _iz()
_ft()
local _iA=_b.Character
local _dS=_iA and _iA:FindFirstChild("HumanoidRootPart")
local _iB=_bX()
if not _dS or not _iB then return end
_2=Instance.new("BodyVelocity")
_2.MaxForce=Vector3.new(9e9,9e9,9e9)
_2.Velocity=Vector3.zero
_2.Parent=_dS
_bb=Instance.new("BodyGyro")
_bb.MaxTorque=Vector3.new(9e9,9e9,9e9)
_bb.P=9e4
_bb.CFrame=_dS.CFrame
_bb.Parent=_dS
_iB.PlatformStand=true
end
_d(_Z.Heartbeat:Connect(function()
if not _a.Fly then return end
local _iC=_b.Character
local _dT=_iC and _iC:FindFirstChild("HumanoidRootPart")
local _fu=_bX()
if not _dT or not _fu or _fu.Health<=0 then return end
if not _2 or not _bb or _2.Parent~=_dT then
_iz()
if not _2 then return end
end
local _lJ=workspace.CurrentCamera
local _fv=_lJ.CFrame.LookVector
local _dU=Vector3.new(_fv.X,0,_fv.Z)
local md=_fu.MoveDirection
local _bw=Vector3.zero
if md.Magnitude>0 and _dU.Magnitude>0.001 then
local _iD=_dU.Unit
local _iE=md:Dot(_iD)
_bw=_fv*_iE+(md-_iD*_iE)
end
if _F:IsKeyDown(Enum.KeyCode.Space)then
_bw=_bw+Vector3.new(0,1,0)
end
if _F:IsKeyDown(Enum.KeyCode.LeftShift)or _F:IsKeyDown(Enum.KeyCode.Q)then
_bw=_bw-Vector3.new(0,1,0)
end
if _bw.Magnitude>1 then _bw=_bw.Unit end
_2.Velocity=_bw*_a.FlySpeed
if _dU.Magnitude>0.001 then
_bb.CFrame=CFrame.lookAt(_dT.Position,_dT.Position+_dU)
end
end))
local BG=Color3.fromRGB(247,245,253)
local _lK=Color3.fromRGB(255,255,255)
local _m=Color3.fromRGB(160,60,255)
local _cT=Color3.fromRGB(200,195,225)
local _iF=Color3.fromRGB(228,223,245)
local _fw=Color3.fromRGB(38,30,66)
local _bY=Color3.fromRGB(132,124,165)
local _fx=Color3.fromRGB(125,20,235)
local _iG=Color3.fromRGB(240,226,255)
local _lL,_lM,_bc,_dV=470,300,42,134
local _g=Instance.new("Frame")
_g.Name="Main"
_g.Size=UDim2.fromOffset(_lL,_lM)
_g.Position=UDim2.fromOffset(40,40)
_g.BackgroundColor3=Color3.new(1,1,1)
_g.BackgroundTransparency=0.12
_g.BorderSizePixel=0
_g.Active=true
_g.Parent=_q
Instance.new("UICorner",_g).CornerRadius=UDim.new(0,14)
local _dW=Instance.new("UIStroke")
_dW.Color=_m
_dW.Thickness=2
_dW.Transparency=0.15
_dW.Parent=_g
local _fy=Instance.new("UIGradient")
_fy.Rotation=90
_fy.Color=ColorSequence.new(BG,Color3.fromRGB(236,226,255))
_fy.Parent=_g
local _fz=Instance.new("UIScale")
_fz.Parent=_g
local _y=Instance.new("Frame")
_y.Name="TopBar"
_y.Size=UDim2.new(1,0,0,_bc)
_y.BackgroundColor3=Color3.new(1,1,1)
_y.BackgroundTransparency=0.04
_y.BorderSizePixel=0
_y.Active=true
_y.Parent=_g
Instance.new("UICorner",_y).CornerRadius=UDim.new(0,14)
local _fA=Instance.new("UIGradient")
_fA.Color=ColorSequence.new(Color3.fromRGB(196,84,255),Color3.fromRGB(122,36,255))
_fA.Parent=_y
local _bZ=Instance.new("Frame")
_bZ.Size=UDim2.new(1,0,0.5,0)
_bZ.Position=UDim2.fromScale(0,0.5)
_bZ.BackgroundColor3=Color3.new(1,1,1)
_bZ.BackgroundTransparency=0.04
_bZ.BorderSizePixel=0
_bZ.Parent=_y
local _iH=Instance.new("UIGradient")
_iH.Color=_fA.Color
_iH.Parent=_bZ
local _bd=Instance.new("TextLabel")
_bd.Size=UDim2.new(1,-100,1,0)
_bd.Position=UDim2.fromOffset(14,0)
_bd.BackgroundTransparency=1
_bd.Font=Enum.Font.GothamBold
_bd.TextSize=17
_bd.TextXAlignment=Enum.TextXAlignment.Left
_bd.TextColor3=Color3.new(1,1,1)
_bd.RichText=true
_bd.Text='Killua Hub  <font color="rgb(240,214,255)" size="12">Prison Life</font>'
_bd.Parent=_y
local _3=Instance.new("TextButton")
_3.Size=UDim2.fromOffset(30,24)
_3.Position=UDim2.new(1,-42,0,9)
_3.BackgroundColor3=Color3.new(1,1,1)
_3.BackgroundTransparency=0.78
_3.Font=Enum.Font.GothamBold
_3.TextSize=18
_3.TextColor3=Color3.new(1,1,1)
_3.Text="-"
_3.Parent=_y
Instance.new("UICorner",_3).CornerRadius=UDim.new(0,6)
local _cU=false
local _z=Instance.new("TextButton")
_z.Name="LockButton"
_z.Size=UDim2.fromOffset(30,24)
_z.Position=UDim2.new(1,-78,0,9)
_z.BackgroundColor3=Color3.new(1,1,1)
_z.BackgroundTransparency=0.78
_z.Font=Enum.Font.GothamBold
_z.TextSize=14
_z.TextColor3=Color3.new(1,1,1)
_z.Text="Mov"
_z.Parent=_y
Instance.new("UICorner",_z).CornerRadius=UDim.new(0,6)
_z.MouseButton1Click:Connect(function()
_cU=not _cU
_z.Text=_cU and"Fix"or"Mov"
_z.BackgroundTransparency=_cU and 0.3 or 0.78
end)
local _cV=Instance.new("Frame")
_cV.Size=UDim2.new(1,0,0,1)
_cV.Position=UDim2.fromOffset(0,_bc)
_cV.BackgroundColor3=_iF
_cV.BorderSizePixel=0
_cV.Parent=_g
local _cW=Instance.new("Frame")
_cW.Size=UDim2.new(0,1,1,-(_bc+1))
_cW.Position=UDim2.fromOffset(_dV,_bc+1)
_cW.BackgroundColor3=_iF
_cW.BorderSizePixel=0
_cW.Parent=_g
local _A=Instance.new("ScrollingFrame")
_A.Name="Sidebar"
_A.Size=UDim2.new(0,_dV,1,-(_bc+1))
_A.Position=UDim2.fromOffset(0,_bc+1)
_A.BackgroundTransparency=1
_A.BorderSizePixel=0
_A.ScrollBarThickness=2
_A.ScrollBarImageColor3=_m
_A.ScrollingDirection=Enum.ScrollingDirection.Y
_A.CanvasSize=UDim2.new()
_A.AutomaticCanvasSize=Enum.AutomaticSize.Y
_A.Parent=_g
local _dX=Instance.new("UIPadding")
_dX.PaddingTop=UDim.new(0,8)
_dX.PaddingLeft=UDim.new(0,8)
_dX.PaddingRight=UDim.new(0,8)
_dX.Parent=_A
local _fB=Instance.new("UIListLayout")
_fB.Padding=UDim.new(0,4)
_fB.SortOrder=Enum.SortOrder.LayoutOrder
_fB.Parent=_A
local _fC={}
local _fD={}
local _r={}
local _iI=true
local _iJ,_iK={},{}
local _fE=0
local function _cX()
_fE=_fE+1
return _fE
end
local function _iL(_iM)
for n,_lN in pairs(_iJ)do
_lN.Visible=(n==_iM)
end
for n,t in pairs(_iK)do
local _cY=(n==_iM)
t.button.BackgroundTransparency=_cY and 0.1 or 1
t.label.TextColor3=_cY and _fx or _bY
t.label.Font=_cY and Enum.Font.GothamBold or Enum.Font.GothamMedium
t.dot.BackgroundColor3=_cY and _m or _cT
t.bar.Visible=_cY
end
end
local function _bM(_b0)
local _B=Instance.new("TextButton")
_B.Name=_b0
_B.Size=UDim2.new(1,0,0,40)
_B.BackgroundColor3=_iG
_B.BackgroundTransparency=1
_B.AutoButtonColor=false
_B.Text=""
_B.LayoutOrder=(_b0=="Creditos")and 1000000 or _cX()
_B.Parent=_A
Instance.new("UICorner",_B).CornerRadius=UDim.new(0,8)
local _b1=Instance.new("Frame")
_b1.Size=UDim2.fromOffset(8,8)
_b1.Position=UDim2.new(0,10,0.5,-4)
_b1.BackgroundColor3=_cT
_b1.BorderSizePixel=0
_b1.Parent=_B
Instance.new("UICorner",_b1).CornerRadius=UDim.new(1,0)
local _bN=Instance.new("Frame")
_bN.Size=UDim2.fromOffset(3,18)
_bN.Position=UDim2.new(0,0,0.5,-9)
_bN.BackgroundColor3=_m
_bN.BorderSizePixel=0
_bN.Visible=false
_bN.Parent=_B
Instance.new("UICorner",_bN).CornerRadius=UDim.new(1,0)
local _O=Instance.new("TextLabel")
_O.Size=UDim2.new(1,-30,1,0)
_O.Position=UDim2.fromOffset(26,0)
_O.BackgroundTransparency=1
_O.Font=Enum.Font.GothamMedium
_O.TextSize=14
_O.TextXAlignment=Enum.TextXAlignment.Left
_O.TextColor3=_bY
_O.Text=_b0
_O.TextScaled=true
Instance.new("UITextSizeConstraint",_O).MaxTextSize=14
_O.Parent=_B
local _p=Instance.new("ScrollingFrame")
_p.Name=_b0.."Page"
_p:SetAttribute("Config",_iI)
_p.Size=UDim2.new(1,-(_dV+1),1,-(_bc+1))
_p.Position=UDim2.fromOffset(_dV+1,_bc+1)
_p.BackgroundTransparency=1
_p.BorderSizePixel=0
_p.ScrollBarThickness=3
_p.ScrollBarImageColor3=_m
_p.CanvasSize=UDim2.new()
_p.AutomaticCanvasSize=Enum.AutomaticSize.Y
_p.Visible=false
_p.Parent=_g
local _cZ=Instance.new("UIPadding")
_cZ.PaddingTop=UDim.new(0,10)
_cZ.PaddingBottom=UDim.new(0,10)
_cZ.PaddingLeft=UDim.new(0,10)
_cZ.PaddingRight=UDim.new(0,12)
_cZ.Parent=_p
local _fF=Instance.new("UIListLayout")
_fF.Padding=UDim.new(0,8)
_fF.SortOrder=Enum.SortOrder.LayoutOrder
_fF.Parent=_p
_B.MouseButton1Click:Connect(function()_iL(_b0)end)
_iJ[_b0]=_p
_iK[_b0]={button=_B,label=_O,dot=_b1,bar=_bN}
return _p
end
local function _s(_lO,_lP)
local _be=Instance.new("Frame")
_be.Size=UDim2.new(1,0,0,_lP or 40)
_be.BackgroundColor3=_lK
_be.BackgroundTransparency=0.2
_be.BorderSizePixel=0
_be.LayoutOrder=_cX()
_be.Parent=_lO
Instance.new("UICorner",_be).CornerRadius=UDim.new(0,10)
local _dY=Instance.new("UIStroke")
_dY.Color=_m
_dY.Transparency=0.82
_dY.Thickness=1
_dY.Parent=_be
local _bx=Instance.new("TextLabel")
_bx.Size=UDim2.new(1,-70,1,0)
_bx.Position=UDim2.fromOffset(12,0)
_bx.BackgroundTransparency=1
_bx.Font=Enum.Font.GothamMedium
_bx.TextSize=14
_bx.TextXAlignment=Enum.TextXAlignment.Left
_bx.TextColor3=_fw
_bx.Parent=_be
return _be,_bx
end
local function _e(_iN,_iO,_iP,_lQ)
local _iQ,_lR=_s(_iN)
_lR.Text=_iO
local _P=Instance.new("TextButton")
_P.Size=UDim2.fromOffset(44,22)
_P.Position=UDim2.new(1,-56,0.5,-11)
_P.BackgroundColor3=_cT
_P.Text=""
_P.AutoButtonColor=false
_P.Parent=_iQ
Instance.new("UICorner",_P).CornerRadius=UDim.new(1,0)
local _by=Instance.new("Frame")
_by.Size=UDim2.fromOffset(18,18)
_by.Position=UDim2.fromOffset(2,2)
_by.BackgroundColor3=Color3.new(1,1,1)
_by.BorderSizePixel=0
_by.Parent=_P
Instance.new("UICorner",_by).CornerRadius=UDim.new(1,0)
local on=_lQ==true
if on then
_P.BackgroundColor3=_m
_by.Position=UDim2.fromOffset(24,2)
end
_P.MouseButton1Click:Connect(function()
on=not on
_cF:Create(_P,TweenInfo.new(0.15),{BackgroundColor3=on and _m or _cT}):Play()
_cF:Create(_by,TweenInfo.new(0.15),{
Position=on and UDim2.fromOffset(24,2)or UDim2.fromOffset(2,2),
}):Play()
_iP(on)
end)
if _iN:GetAttribute("Config")then
_fC[_iO]={
get=function()return on end,
set=function(v)
on=(v==true)
_P.BackgroundColor3=on and _m or _cT
_by.Position=on and UDim2.fromOffset(24,2)or UDim2.fromOffset(2,2)
_iP(on)
end,
}
end
return _iQ
end
local function _b2(_lS,_lT,_lU,_dZ,_lV,_lW)
local _fG,_iR=_s(_lS)
_iR.Size=UDim2.new(0,_lU,1,0)
_iR.Text=_lT
local function _iS(_lX,_lY)
local b=Instance.new("TextButton")
b.Size=UDim2.fromOffset(30,24)
b.Position=UDim2.new(1,_lY,0.5,-12)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=16
b.TextColor3=Color3.new(1,1,1)
b.Text=_lX
b.AutoButtonColor=true
b.Parent=_fG
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
return b
end
local _lZ=_iS("-",-112)
local _l0=_iS("+",-42)
local _4=Instance.new("TextLabel")
_4.Size=UDim2.fromOffset(34,24)
_4.Position=UDim2.new(1,-80,0.5,-12)
_4.BackgroundTransparency=1
_4.Font=Enum.Font.GothamBold
_4.TextSize=13
_4.TextColor3=_fw
_4.Text=_dZ()
_4.Parent=_fG
_lZ.MouseButton1Click:Connect(function()
_lV()
_4.Text=_dZ()
end)
_l0.MouseButton1Click:Connect(function()
_lW()
_4.Text=_dZ()
end)
table.insert(_fD,function()_4.Text=_dZ()end)
return _fG
end
local _d0={}
local function _b3(_l1,fn)
local ok,_l2=pcall(fn)
if not ok then
table.insert(_d0,_l1..": "..tostring(_l2))
end
end
_b3("Main/Aimbot",function()
local _iT=_bM("Main")
local _f=_bM("Aimbot")
local function _fH(_l3,_l4,_d1,_fI,_l5)
local _iU,_iV=_s(_l3)
_iV.Size=UDim2.new(0,100,1,0)
_iV.Text=_l4
local _H=Instance.new("TextButton")
_H.Size=UDim2.fromOffset(124,24)
_H.Position=UDim2.new(1,-136,0.5,-12)
_H.BackgroundColor3=_m
_H.Font=Enum.Font.GothamBold
_H.TextSize=12
_H.TextColor3=Color3.new(1,1,1)
_H.AutoButtonColor=true
_H.Parent=_iU
Instance.new("UICorner",_H).CornerRadius=UDim.new(0,6)
local function _iW(_iX)
for _,o in ipairs(_d1)do
if o[2]==_iX then return o[1]end
end
return tostring(_iX)
end
_H.Text=_iW(_fI())
_H.MouseButton1Click:Connect(function()
local _iY=1
for i,o in ipairs(_d1)do
if o[2]==_fI()then
_iY=i
break
end
end
local _iZ=_d1[(_iY%#_d1)+1]
_l5(_iZ[2])
_H.Text=_iZ[1]
end)
table.insert(_fD,function()_H.Text=_iW(_fI())end)
return _iU
end
local function _l6(_bO)
_bO=string.lower((_bO or""):gsub("^%s+",""):gsub("%s+$",""))
if _bO==""then return nil end
local _fJ
for _,p in ipairs(_Y:GetPlayers())do
local n,d=string.lower(p.Name),string.lower(p.DisplayName)
if n==_bO or d==_bO then return p.Name end
if not _fJ and(n:find(_bO,1,true)or d:find(_bO,1,true))then
_fJ=p.Name
end
end
return _fJ or _bO
end
local function _i0(_i1,_l7,_c0)
local _i2,_l8=_s(_i1)
_l8:Destroy()
local _n=Instance.new("TextBox")
_n.Size=UDim2.new(1,-136,0,26)
_n.Position=UDim2.fromOffset(8,7)
_n.BackgroundColor3=_iG
_n.Font=Enum.Font.GothamMedium
_n.TextSize=12
_n.TextColor3=_fw
_n.PlaceholderText=_l7
_n.PlaceholderColor3=_bY
_n.Text=""
_n.ClearTextOnFocus=false
_n.TextXAlignment=Enum.TextXAlignment.Left
_n.Parent=_i2
Instance.new("UICorner",_n).CornerRadius=UDim.new(0,6)
local _i3=Instance.new("UIPadding")
_i3.PaddingLeft=UDim.new(0,6)
_i3.Parent=_n
local function _i4(_l9,_ma,_mb)
local b=Instance.new("TextButton")
b.Size=UDim2.fromOffset(_mb,24)
b.Position=UDim2.new(1,_ma,0.5,-12)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=12
b.TextColor3=Color3.new(1,1,1)
b.Text=_l9
b.AutoButtonColor=true
b.Parent=_i2
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
return b
end
local _mc=_i4("Add",-120,44)
local _md=_i4("Limpar",-68,52)
local _bz=Instance.new("Frame")
_bz.Size=UDim2.new(1,0,0,0)
_bz.AutomaticSize=Enum.AutomaticSize.Y
_bz.BackgroundTransparency=1
_bz.BorderSizePixel=0
_bz.LayoutOrder=_cX()
_bz.Parent=_i1
local _fK=Instance.new("UIListLayout")
_fK.Padding=UDim.new(0,6)
_fK.SortOrder=Enum.SortOrder.LayoutOrder
_fK.Parent=_bz
local function _d2()
for _,c in ipairs(_bz:GetChildren())do
if c:IsA("GuiObject")then c:Destroy()end
end
for i,_me in ipairs(_c0)do
local r,l=_s(_bz,30)
l.Text=_me
l.TextSize=13
local x=Instance.new("TextButton")
x.Size=UDim2.fromOffset(28,22)
x.Position=UDim2.new(1,-38,0.5,-11)
x.BackgroundColor3=_m
x.Font=Enum.Font.GothamBold
x.TextSize=13
x.TextColor3=Color3.new(1,1,1)
x.Text="x"
x.Parent=r
Instance.new("UICorner",x).CornerRadius=UDim.new(0,6)
x.MouseButton1Click:Connect(function()
table.remove(_c0,i)
_d2()
end)
end
end
local function _i5()
local _fL=_l6(_n.Text)
if not _fL then return end
for _,_mf in ipairs(_c0)do
if string.lower(_mf)==string.lower(_fL)then
_n.Text=""
return
end
end
table.insert(_c0,_fL)
_n.Text=""
_d2()
end
_mc.MouseButton1Click:Connect(_i5)
_n.FocusLost:Connect(function(_mg)
if _mg then _i5()end
end)
_md.MouseButton1Click:Connect(function()
table.clear(_c0)
_d2()
end)
_d2()
end
_e(_f,"Aimbot (Silent)",function(v)
_a.Aimbot=v
if not v then
_o=nil
_bL=nil
end
end)
_e(_f,"Autoshoot",function(v)
_a.Autoshoot=v
end)
_e(_f,"Auto Reload",function(v)
_a.AutoReload=v
end)
_fH(_f,"Metodo",{
{"Raycast","Raycast"},
{"FindPartOnRay","FindPartOnRay"},
{"RayIgnoreList","FindPartOnRayWithIgnoreList"},
{"RayWhitelist","FindPartOnRayWithWhitelist"},
},function()return _a.Method end,function(v)_a.Method=v end)
_fH(_f,"Parte alvo",{
{"Head","Head"},
{"HumanoidRootPart","HumanoidRootPart"},
{"Torso","Torso"},
{"Random","Random"},
},function()return _a.TargetPart end,function(v)_a.TargetPart=v end)
_fH(_f,"Modo de mira",{
{"FOV","FOV"},
{"Distancia","Distance"},
},function()return _a.AimMode end,function(v)_a.AimMode=v end)
_b2(_f,"Hit chance",100,
function()return _a.HitChance.."%"end,
function()_a.HitChance=math.clamp(_a.HitChance-5,0,100)end,
function()_a.HitChance=math.clamp(_a.HitChance+5,0,100)end)
local function _i6(_mh)
_a.Smoothing=math.clamp(math.floor((_a.Smoothing+_mh)*10+0.5)/10,0,1)
end
_b2(_f,"Smoothing",100,
function()return string.format("%.1f",_a.Smoothing)end,
function()_i6(-0.1)end,
function()_i6(0.1)end)
_b2(_f,"Distancia max.",110,
function()return tostring(_a.AimDist)end,
function()_a.AimDist=math.clamp(_a.AimDist-_a.AimDistStep,_a.AimDistMin,_a.AimDistMax)end,
function()_a.AimDist=math.clamp(_a.AimDist+_a.AimDistStep,_a.AimDistMin,_a.AimDistMax)end)
_e(_f,"Mostrar FOV",function(v)
_a.FOVEnabled=v
end,true)
_b2(_f,"Raio do FOV",100,
function()return tostring(_a.FOV)end,
function()_a.FOV=math.clamp(_a.FOV-_a.Step,_a.MinFOV,_a.MaxFOV);_eE()end,
function()_a.FOV=math.clamp(_a.FOV+_a.Step,_a.MinFOV,_a.MaxFOV);_eE()end)
_b2(_f,"Espessura FOV",110,
function()return tostring(_a.FOVThickness)end,
function()_a.FOVThickness=math.clamp(_a.FOVThickness-1,1,6);_bS.Thickness=_a.FOVThickness end,
function()_a.FOVThickness=math.clamp(_a.FOVThickness+1,1,6);_bS.Thickness=_a.FOVThickness end)
local _mi,_i7=_s(_f)
_i7.Size=UDim2.new(0,70,1,0)
_i7.Text="Cor FOV"
local _i8={
{name="Verde",color=Color3.fromRGB(0,255,80)},
{name="Azul escuro",color=Color3.fromRGB(0,40,160)},
{name="Vermelho",color=Color3.fromRGB(255,30,30)},
{name="Preto",color=Color3.fromRGB(0,0,0)},
}
local _i9={}
local function _fM(_fN)
_a.FOVColorIndex=_fN
_bS.Color=_i8[_fN].color
for i,b in ipairs(_i9)do
local st=b:FindFirstChildOfClass("UIStroke")
if i==_fN then
st.Color=_fx
st.Thickness=2
else
st.Color=Color3.fromRGB(205,200,225)
st.Thickness=1
end
end
end
for i,c in ipairs(_i8)do
local b=Instance.new("TextButton")
b.Name=c.name
b.Size=UDim2.fromOffset(28,24)
b.Position=UDim2.new(1,-140+(i-1)*34,0.5,-12)
b.BackgroundColor3=c.color
b.Text=""
b.AutoButtonColor=false
b.Parent=_mi
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
Instance.new("UIStroke",b)
_i9[i]=b
b.MouseButton1Click:Connect(function()_fM(i)end)
end
_fM(1)
_r.selectFOVColor=_fM
_e(_f,"Team Check",function(v)_a.TeamCheck=v end,true)
_e(_f,"Wall Check",function(v)_a.WallCheck=v end,true)
_e(_f,"Ignorar amigos",function(v)_a.FriendCheck=v end,true)
_e(_f,"Ignorar ForceField",function(v)_a.ForceFieldCheck=v end,true)
_e(_f,"Ignorar caidos",function(v)_a.IgnoreDowned=v end,true)
_e(_f,"Prever movimento",function(v)_a.Predict=v end,true)
_e(_f,"Hostile Check",function(v)_a.HostileCheck=v end,false)
_e(_f,"Trespass Check",function(v)_a.TrespassCheck=v end,false)
_e(_f,"Mirar Inmates",function(v)_a.TargetTeams.Inmates=v end,_a.TargetTeams.Inmates)
_e(_f,"Mirar Guards",function(v)_a.TargetTeams.Guards=v end,_a.TargetTeams.Guards)
_e(_f,"Mirar Criminals",function(v)_a.TargetTeams.Criminals=v end,_a.TargetTeams.Criminals)
_i0(_f,"Mirar so em (nome)",_a.TargetOnPlayer)
_i0(_f,"Ignorar jogador (nome)",_a.IgnoreTargets)
local _Q
local _c1
local _mj=_e(_iT,"Trocar armas",function(v)
_a.SwapWeapons=v
if not v then _dP=0 end
if v and _c1 then _c1()end
end)
local _5=Instance.new("TextButton")
_5.Size=UDim2.fromOffset(30,24)
_5.Position=UDim2.new(1,-96,0.5,-12)
_5.BackgroundColor3=_m
_5.Font=Enum.Font.GothamBold
_5.TextSize=16
_5.TextColor3=Color3.new(1,1,1)
_5.Text="-"
_5.Parent=_mj
Instance.new("UICorner",_5).CornerRadius=UDim.new(0,6)
local _I=Instance.new("Frame")
_I.Name="SwapGroup"
_I.Size=UDim2.new(1,0,0,0)
_I.AutomaticSize=Enum.AutomaticSize.Y
_I.BackgroundTransparency=1
_I.BorderSizePixel=0
_I.LayoutOrder=_cX()
_I.Parent=_iT
local _fO=Instance.new("UIListLayout")
_fO.Padding=UDim.new(0,8)
_fO.SortOrder=Enum.SortOrder.LayoutOrder
_fO.Parent=_I
local _mk,_ja=_s(_I)
_ja.Size=UDim2.new(0,110,1,0)
_ja.Text="Escolher armas"
local _bf=Instance.new("TextButton")
_bf.Size=UDim2.fromOffset(70,24)
_bf.Position=UDim2.new(1,-80,0.5,-12)
_bf.BackgroundColor3=_m
_bf.Font=Enum.Font.GothamBold
_bf.TextSize=12
_bf.TextColor3=Color3.new(1,1,1)
_bf.Text="Atualizar"
_bf.Parent=_mk
Instance.new("UICorner",_bf).CornerRadius=UDim.new(0,6)
_Q=Instance.new("Frame")
_Q.Name="WeaponList"
_Q.Size=UDim2.new(1,0,0,0)
_Q.AutomaticSize=Enum.AutomaticSize.Y
_Q.BackgroundTransparency=1
_Q.BorderSizePixel=0
_Q.LayoutOrder=_cX()
_Q.Parent=_I
local _fP=Instance.new("UIListLayout")
_fP.Padding=UDim.new(0,8)
_fP.SortOrder=Enum.SortOrder.LayoutOrder
_fP.Parent=_Q
_c1=function()
for _,_jb in ipairs(_Q:GetChildren())do
if _jb:IsA("GuiObject")then _jb:Destroy()end
end
local _fQ,_fR={},{}
for _,t in ipairs(_ip())do
if not _fQ[t.Name]then
_fQ[t.Name]=true
table.insert(_fR,t.Name)
end
end
for _jc in pairs(_a.SwapSelected)do
if not _fQ[_jc]then _a.SwapSelected[_jc]=nil end
end
if#_fR==0 then
local _nq,_fS=_s(_Q)
_fS.Size=UDim2.new(1,-24,1,0)
_fS.TextColor3=_bY
_fS.Text="Nenhuma arma encontrada"
return
end
for _,_fT in ipairs(_fR)do
_e(_Q,_fT,function(on)
_a.SwapSelected[_fT]=on or nil
end,_a.SwapSelected[_fT]==true)
end
end
_bf.MouseButton1Click:Connect(_c1)
_c1()
_5.MouseButton1Click:Connect(function()
_I.Visible=not _I.Visible
_5.Text=_I.Visible and"-"or"+"
end)
end)
_b3("ESP",function()
local _d3=_bM("ESP")
_e(_d3,"ESP",function(v)
_a.ESP=v
if v then
_g3()
_dp()
else
_g5()
end
end)
_e(_d3,"Linha ESP",function(v)_a.ESPLine=v;_dp()end)
_e(_d3,"Caixa ESP",function(v)_a.ESPBox=v;_dp()end)
_e(_d3,"Nick",function(v)_a.ESPName=v;_dp()end)
end)
_b3("Player",function()
local _d4=_bM("Player")
_e(_d4,"Speed",function(v)
_a.Speed=v
if v then
local _fU=_bX()
if _fU and _fU.WalkSpeed~=_a.SpeedValue then
_iu=_fU.WalkSpeed
end
else
_iw()
end
end)
_b2(_d4,"Velocidade",90,
function()return tostring(_a.SpeedValue)end,
function()_a.SpeedValue=math.clamp(_a.SpeedValue-_a.SpeedStep,_a.MinSpeed,_a.MaxSpeed)end,
function()_a.SpeedValue=math.clamp(_a.SpeedValue+_a.SpeedStep,_a.MinSpeed,_a.MaxSpeed)end)
_e(_d4,"Noclip",function(v)
_a.Noclip=v
if not v then _im()end
end)
_e(_d4,"Pulo infinito",function(v)
_a.InfJump=v
end)
end)
_iI=false
_b3("Conf",function()
do
local _jd=game:GetService("HttpService")
local _c2="KilluaHub_config.json"
local _fV="KilluaHub_autoload.txt"
local _fW=_bM("Conf")
local _je={
{name="FOV",min=_a.MinFOV,max=_a.MaxFOV},
{name="HitChance",min=0,max=100},
{name="Smoothing",min=0,max=1},
{name="AimDist",min=_a.AimDistMin,max=_a.AimDistMax},
{name="FOVThickness",min=1,max=6},
{name="SpeedValue",min=_a.MinSpeed,max=_a.MaxSpeed},
{name="Method",allowed={Raycast=true,FindPartOnRay=true,
FindPartOnRayWithIgnoreList=true,FindPartOnRayWithWhitelist=true}},
{name="TargetPart",allowed={Head=true,HumanoidRootPart=true,Torso=true,Random=true}},
{name="AimMode",allowed={FOV=true,Distance=true}},
}
local _nr,_b4=_s(_fW,40)
_b4.Size=UDim2.new(1,-24,1,0)
_b4.TextSize=12
_b4.TextWrapped=true
_b4.TextColor3=_bY
_b4.Text="Salva as opcoes ativas do hub neste aparelho."
local function _J(_ml,_mm)
_b4.Text=_ml
_b4.TextColor3=_mm and Color3.fromRGB(0,150,60)or Color3.fromRGB(220,50,50)
end
local function _mn()
local _d5={version=1,switches={},values={}}
for _mo,_mp in pairs(_fC)do
_d5.switches[_mo]=_mp.get()
end
for _,_jf in ipairs(_je)do
_d5.values[_jf.name]=_a[_jf.name]
end
_d5.values.FOVColorIndex=_a.FOVColorIndex
return _d5
end
local function _mq(_d6)
local _fX=type(_d6.values)=="table"and _d6.values or{}
local _mr=type(_d6.switches)=="table"and _d6.switches or{}
for _,_b5 in ipairs(_je)do
local v=_fX[_b5.name]
if _b5.allowed then
if type(v)=="string"and _b5.allowed[v]then _a[_b5.name]=v end
elseif type(v)=="number"then
_a[_b5.name]=math.clamp(v,_b5.min,_b5.max)
end
end
_eE()
_bS.Thickness=_a.FOVThickness
if type(_fX.FOVColorIndex)=="number"and _r.selectFOVColor then
local _fY=math.floor(_fX.FOVColorIndex)
if _fY>=1 and _fY<=4 then pcall(_r.selectFOVColor,_fY)end
end
for _,_ms in ipairs(_fD)do
pcall(_ms)
end
for _mt,_mu in pairs(_fC)do
local v=_mr[_mt]
if type(v)=="boolean"then
pcall(_mu.set,v)
end
end
end
local function _mv()
if not writefile then
_J("Seu executor nao consegue salvar arquivos",false)
return
end
local ok=pcall(function()
writefile(_c2,_jd:JSONEncode(_mn()))
end)
if ok then _J("Configuracoes salvas!",true)else _J("Falha ao salvar",false)end
end
local function _jg(_d7)
if not(readfile and isfile)then
if not _d7 then _J("Seu executor nao consegue ler arquivos",false)end
return
end
local _mw,_mx=pcall(isfile,_c2)
if not(_mw and _mx)then
if not _d7 then _J("Nenhuma configuracao salva ainda",false)end
return
end
local ok,_jh=pcall(function()
return _jd:JSONDecode(readfile(_c2))
end)
if not ok or type(_jh)~="table"then
if not _d7 then _J("Arquivo de configuracao invalido",false)end
return
end
_mq(_jh)
if not _d7 then _J("Configuracoes carregadas!",true)end
end
local function _my()
if not delfile then
_J("Seu executor nao consegue apagar arquivos",false)
return
end
local _mz,_mA=pcall(isfile or function()return false end,_c2)
if not(_mz and _mA)then
_J("Nenhuma configuracao salva",false)
return
end
local ok=pcall(delfile,_c2)
if ok then _J("Configuracao apagada",true)else _J("Falha ao apagar",false)end
end
local function _fZ(_mB,_mC)
local _mD,_mE=_s(_fW,40)
_mE:Destroy()
local b=Instance.new("TextButton")
b.Size=UDim2.new(1,-16,0,28)
b.Position=UDim2.fromOffset(8,6)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=13
b.TextColor3=Color3.new(1,1,1)
b.Text=_mB
b.Parent=_mD
Instance.new("UICorner",b).CornerRadius=UDim.new(0,8)
b.MouseButton1Click:Connect(_mC)
end
_fZ("Salvar configuracoes",_mv)
_fZ("Carregar configuracoes",function()_jg(false)end)
local function _ji()
if not(isfile and readfile)then return false end
local ok,_mF=pcall(function()
return isfile(_fV)and readfile(_fV)or""
end)
return ok and _mF=="1"
end
_e(_fW,"Carregar ao iniciar",function(v)
if writefile then
pcall(writefile,_fV,v and"1"or"0")
end
if v then
_J("Vai carregar a configuracao salva ao abrir o hub",true)
else
_J("Carregamento automatico desligado",true)
end
end,_ji())
_fZ("Apagar configuracao salva",_my)
_r.load=_jg
_r.autoloadEnabled=_ji
end
end)
_b3("Creditos",function()
local _mG=_bM("Creditos")
do
local _ns,_jj=_s(_mG)
_jj.Size=UDim2.new(1,-24,1,0)
_jj.Text="feito por killua_ds22"
end
end)
_b3("ADMIN",function()
if _gt then
local _c3=_bM("ADMIN")
_e(_c3,"Fly",function(v)
_a.Fly=v
if v then _iz()else _ft()end
end)
_b2(_c3,"Velocidade fly",110,
function()return tostring(_a.FlySpeed)end,
function()_a.FlySpeed=math.clamp(_a.FlySpeed-_a.FlyStep,_a.FlyMin,_a.FlyMax)end,
function()_a.FlySpeed=math.clamp(_a.FlySpeed+_a.FlyStep,_a.FlyMin,_a.FlyMax)end)
_e(_c3,"Cor da bala",function(v)
_dI=v
end)
local _mH,_jk=_s(_c3,74)
_jk.Size=UDim2.new(0,44,1,0)
_jk.Text="Cor"
local _jl={
{name="Amarelo",color=Color3.fromRGB(255,255,0)},
{name="Vermelho",color=Color3.fromRGB(255,40,40)},
{name="Azul",color=Color3.fromRGB(40,120,255)},
{name="Verde",color=Color3.fromRGB(0,255,80)},
{name="Roxo",color=Color3.fromRGB(170,70,255)},
{name="Rosa",color=Color3.fromRGB(255,100,200)},
{name="Branco",color=Color3.fromRGB(255,255,255)},
{name="Preto",color=Color3.fromRGB(0,0,0)},
{name="Laranja",color=Color3.fromRGB(255,140,0)},
{name="Ciano",color=Color3.fromRGB(0,230,255)},
}
local _jm={}
local function _jn(_jo)
_fj=_jl[_jo].color
for i,b in ipairs(_jm)do
local st=b:FindFirstChildOfClass("UIStroke")
if i==_jo then
st.Color=_fx
st.Thickness=2.5
else
st.Color=Color3.fromRGB(205,200,225)
st.Thickness=1
end
end
end
for i,c in ipairs(_jl)do
local b=Instance.new("TextButton")
b.Name=c.name
local _mI=(i-1)%5
local _mJ=math.floor((i-1)/5)
b.Size=UDim2.fromOffset(28,28)
b.Position=UDim2.new(1,-198+_mI*38,0,8+_mJ*34)
b.BackgroundColor3=c.color
b.Text=""
b.AutoButtonColor=false
b.Parent=_mH
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
local st=Instance.new("UIStroke")
st.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
st.Parent=b
_jm[i]=b
b.MouseButton1Click:Connect(function()_jn(i)end)
end
_jn(1)
local _nt,_c4=_s(_c3,62)
_c4.Size=UDim2.new(1,-24,1,0)
_c4.TextSize=12
_c4.TextWrapped=true
_c4.TextColor3=_bY
_c4.Text="Joystick/WASD anda na direcao da camera. PC: Space sobe, Shift/Q desce. Celular: olhe pra cima ou pra baixo."
end
end)
_b3("COISAX_DDONO",function()
if not _el then return end
local _f0=_bM("COISAX_DDONO")
local _f1=Enum.Font.Code
local _bA=nil
local _bg=nil
local _c,_i,_t,_d8
local _bB,_b6,_b7
local _jp,_d9,_c5
local function _ea()
_bA=nil
local _jq=workspace.CurrentCamera
local _jr=_bX()
if _jq and _jr then _jq.CameraSubject=_jr end
end
local function _mK(_js)
_bA=_js
local _jt=workspace.CurrentCamera
local _ju=_js.Character
local _jv=_ju and _ju:FindFirstChildOfClass("Humanoid")
if _jt and _jv then _jt.CameraSubject=_jv end
end
local function _eb()
if _b7 then
_b7.Text=(_bA~=nil and _bA==_bg)and"UNVIEW"or"VIEW"
end
end
local function _mL(_mM)
local _ec=_b.Character
local _mN=_ec and _ec:FindFirstChild("HumanoidRootPart")
local _jw=_mM.Character
local _jx=_jw and _jw:FindFirstChild("HumanoidRootPart")
if _ec and _mN and _jx then
_ec:PivotTo(_jx.CFrame*CFrame.new(0,0,3))
end
end
_d(_Z.Heartbeat:Connect(function()
if not _bA then return end
if not _bA.Parent then
_ea()
_eb()
return
end
local _jy=_bA.Character
local _f2=_jy and _jy:FindFirstChildOfClass("Humanoid")
local _f3=workspace.CurrentCamera
if _f2 and _f3 and _f3.CameraSubject~=_f2 then
_f3.CameraSubject=_f2
end
end))
local function _c6(_mO,x,y,w,h,_mP,_mQ,_mR)
local l=Instance.new("TextLabel")
l.Position=UDim2.fromOffset(x,y)
l.Size=UDim2.new(0,w,0,h)
l.BackgroundTransparency=1
l.Font=_f1
l.TextSize=_mP
l.TextColor3=_mQ
l.TextXAlignment=Enum.TextXAlignment.Left
l.Text=_mR
l.Parent=_mO
return l
end
local function _f4(_mS,_mT,_mU)
local b=Instance.new("TextButton")
b.BackgroundColor3=Color3.fromRGB(28,28,36)
b.AutoButtonColor=true
b.Font=_f1
b.TextSize=12
b.TextColor3=_mU
b.Text=_mT
b.Parent=_mS
Instance.new("UICorner",b).CornerRadius=UDim.new(0,4)
local st=Instance.new("UIStroke")
st.Color=Color3.fromRGB(55,55,68)
st.Thickness=1
st.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
st.Parent=b
return b
end
local _jz=false
local function _mV()
if _jz then return end
_jz=true
_c=Instance.new("Frame")
_c.Name="KilluaPlayerList"
_c.Size=UDim2.fromOffset(322,310)
_c.Position=UDim2.fromOffset(24,120)
_c.BackgroundColor3=Color3.fromRGB(12,12,16)
_c.BorderSizePixel=0
_c.Active=true
_c.Visible=false
_c.Parent=_q
Instance.new("UICorner",_c).CornerRadius=UDim.new(0,6)
local _f5=Instance.new("UIStroke")
_f5.Color=Color3.fromRGB(50,50,62)
_f5.Thickness=1.5
_f5.Parent=_c
local _b8=Instance.new("Frame")
_b8.Size=UDim2.new(1,0,0,40)
_b8.BackgroundTransparency=1
_b8.Active=true
_b8.Parent=_c
_c6(_b8,14,10,200,20,15,Color3.fromRGB(235,235,240),"PLAYERLIST")
local _bh=Instance.new("TextButton")
_bh.Size=UDim2.fromOffset(30,26)
_bh.Position=UDim2.new(1,-40,0,7)
_bh.BackgroundColor3=Color3.fromRGB(24,24,30)
_bh.Font=_f1
_bh.TextSize=14
_bh.TextColor3=Color3.fromRGB(235,235,240)
_bh.Text="X"
_bh.Parent=_b8
Instance.new("UICorner",_bh).CornerRadius=UDim.new(0,4)
_d8=_c6(_c,14,44,200,12,10,Color3.fromRGB(120,120,132),"PLAYERS / 0")
_i=Instance.new("ScrollingFrame")
_i.Position=UDim2.fromOffset(10,62)
_i.Size=UDim2.new(1,-20,1,-72)
_i.BackgroundTransparency=1
_i.BorderSizePixel=0
_i.ScrollBarThickness=3
_i.ScrollBarImageColor3=Color3.fromRGB(90,90,104)
_i.CanvasSize=UDim2.new()
_i.AutomaticCanvasSize=Enum.AutomaticSize.Y
_i.Parent=_c
local _f6=Instance.new("UIListLayout")
_f6.Padding=UDim.new(0,4)
_f6.SortOrder=Enum.SortOrder.LayoutOrder
_f6.Parent=_i
_t=Instance.new("Frame")
_t.Position=UDim2.fromOffset(10,52)
_t.Size=UDim2.new(1,-20,1,-62)
_t.BackgroundColor3=Color3.fromRGB(18,18,24)
_t.BorderSizePixel=0
_t.Visible=false
_t.Parent=_c
Instance.new("UICorner",_t).CornerRadius=UDim.new(0,5)
local _f7=_f4(_t,"< VOLTAR",Color3.fromRGB(180,180,195))
_f7.Position=UDim2.fromOffset(8,8)
_f7.Size=UDim2.fromOffset(82,24)
local _b9=Instance.new("Frame")
_b9.Position=UDim2.fromOffset(12,44)
_b9.Size=UDim2.fromOffset(72,72)
_b9.BackgroundColor3=Color3.fromRGB(30,30,40)
_b9.BorderSizePixel=0
_b9.Parent=_t
Instance.new("UICorner",_b9).CornerRadius=UDim.new(0,6)
_bB=Instance.new("ImageLabel")
_bB.Size=UDim2.fromScale(1,1)
_bB.BackgroundTransparency=1
_bB.Image=""
_bB.Parent=_b9
Instance.new("UICorner",_bB).CornerRadius=UDim.new(0,6)
_b6={}
local _mW={
Color3.fromRGB(235,235,240),Color3.fromRGB(120,120,132),Color3.fromRGB(120,120,132),
Color3.fromRGB(120,120,132),Color3.fromRGB(120,120,132),
}
for i=1,5 do
local _mX=(i==1)and 14 or 11
_b6[i]=_c6(_t,94,44+(i-1)*17,190,16,_mX,_mW[i],"")
end
_b7=_f4(_t,"VIEW",Color3.fromRGB(90,200,255))
_b7.AnchorPoint=Vector2.new(0,1)
_b7.Position=UDim2.new(0,10,1,-10)
_b7.Size=UDim2.new(0.5,-15,0,34)
local _ed=_f4(_t,"TP",Color3.fromRGB(110,230,140))
_ed.AnchorPoint=Vector2.new(1,1)
_ed.Position=UDim2.new(1,-10,1,-10)
_ed.Size=UDim2.new(0.5,-15,0,34)
_b7.MouseButton1Click:Connect(function()
if not _bg then return end
if _bA==_bg then
_ea()
else
_mK(_bg)
end
_eb()
end)
_ed.MouseButton1Click:Connect(function()
if _bg then _mL(_bg)end
end)
local _f8,_jA,_c7=false,nil,nil
_b8.InputBegan:Connect(function(_f9)
if _f9.UserInputType==Enum.UserInputType.MouseButton1
or _f9.UserInputType==Enum.UserInputType.Touch then
_f8=true
_jA=_f9.Position
_c7=_c.Position
end
end)
_d(_F.InputChanged:Connect(function(_ga)
if _f8 and(_ga.UserInputType==Enum.UserInputType.MouseMovement
or _ga.UserInputType==Enum.UserInputType.Touch)then
local _jB=_ga.Position-_jA
_c.Position=UDim2.new(_c7.X.Scale,_c7.X.Offset+_jB.X,
_c7.Y.Scale,_c7.Y.Offset+_jB.Y)
end
end))
_d(_F.InputEnded:Connect(function(_jC)
if _jC.UserInputType==Enum.UserInputType.MouseButton1
or _jC.UserInputType==Enum.UserInputType.Touch then
_f8=false
end
end))
_bh.MouseButton1Click:Connect(function()
_c.Visible=false
if _r.ownerPanelClosed then _r.ownerPanelClosed()end
end)
_f7.MouseButton1Click:Connect(function()
_d9()
end)
end
_jp=function(_6)
_bg=_6
_i.Visible=false
_d8.Visible=false
_t.Visible=true
local _mY=_6.DisplayName~=""and _6.DisplayName or _6.Name
_b6[1].Text=_mY
_b6[2].Text="Username: @".._6.Name
_b6[3].Text="User ID: "..tostring(_6.UserId)
_b6[4].Text="AccAge: "..tostring(_6.AccountAge).." dias"
_b6[5].Text="Team: "..(_6.Team and _6.Team.Name or"-")
_bB.Image=""
task.spawn(function()
local ok,_mZ=pcall(function()
return _Y:GetUserThumbnailAsync(_6.UserId,Enum.ThumbnailType.HeadShot,Enum.ThumbnailSize.Size100x100)
end)
if ok and _bg==_6 and _bB then
_bB.Image=_mZ
end
end)
_eb()
end
_d9=function()
_bg=nil
_t.Visible=false
_i.Visible=true
_d8.Visible=true
_c5()
end
_c5=function()
if not _i then return end
for _,c in ipairs(_i:GetChildren())do
if c:IsA("GuiObject")then c:Destroy()end
end
local _gb=_Y:GetPlayers()
table.sort(_gb,function(a,b)
return string.lower(a.DisplayName)<string.lower(b.DisplayName)
end)
_d8.Text="PLAYERS / "..#_gb
for i,_cu in ipairs(_gb)do
local _7=Instance.new("TextButton")
_7.Size=UDim2.new(1,-6,0,54)
_7.BackgroundColor3=Color3.fromRGB(22,22,28)
_7.AutoButtonColor=false
_7.Text=""
_7.LayoutOrder=i
_7.Parent=_i
Instance.new("UICorner",_7).CornerRadius=UDim.new(0,4)
local _ee=Instance.new("Frame")
_ee.Size=UDim2.new(0,4,1,0)
_ee.BackgroundColor3=_cu.TeamColor.Color
_ee.BorderSizePixel=0
_ee.Parent=_7
local _m0=_cu.DisplayName~=""and _cu.DisplayName or _cu.Name
_c6(_7,14,8,220,18,14,Color3.fromRGB(235,235,240),_m0)
_c6(_7,14,29,220,14,11,Color3.fromRGB(110,110,124),"@".._cu.Name)
_7.MouseButton1Click:Connect(function()
_jp(_cu)
end)
end
end
_d(_Y.PlayerRemoving:Connect(function(_jD)
if _bA==_jD then
_ea()
_eb()
end
if _c and _c.Visible then
if _bg==_jD then
_d9()
elseif _i.Visible then
task.defer(_c5)
end
end
end))
_d(_Y.PlayerAdded:Connect(function()
if _c and _c.Visible and _i.Visible then
task.defer(_c5)
end
end))
task.spawn(function()
while _bp.KilluaAimToken==_cG do
task.wait(3)
if _c and _c.Visible and _i.Visible then
pcall(_c5)
end
end
end)
local _c8=nil
local _nu,_ca=_s(_f0,46)
_ca.Size=UDim2.new(1,-24,1,0)
_ca.TextSize=12
_ca.TextWrapped=true
_ca.TextColor3=_bY
_ca.Text="Abra a PlayerList ou toque em Fugir da prisao."
local function _c9(_m1,_m2)
_ca.Text=_m1
_ca.TextColor3=_m2 and Color3.fromRGB(0,150,60)or Color3.fromRGB(220,50,50)
end
local function _m3()
local _jE=game:GetService("Teams"):FindFirstChild("Criminals")
for _,_cb in ipairs(workspace:GetDescendants())do
if _cb:IsA("SpawnLocation")then
local _m4=string.lower(_cb.Name.." "..(_cb.Parent and _cb.Parent.Name or""))
local _m5=string.find(_m4,"criminal",1,true)~=nil
local _m6=_jE~=nil and not _cb.Neutral and _cb.TeamColor==_jE.TeamColor
if _m5 or _m6 then
return _cb.CFrame+Vector3.new(0,4,0)
end
end
end
return nil
end
local function _m7()
local _jF=_b.Character
if not _jF then
_c9("Personagem nao encontrado",false)
return false
end
if not _c8 then
_c8=_m3()
end
if not _c8 then
_c9("Ponto de fuga nao encontrado. Va para fora da prisao e toque em Salvar posicao de fuga.",false)
return false
end
_jF:PivotTo(_c8)
_c9("Teleportado para o ponto de fuga",true)
return true
end
local function _gc(_m8,_m9)
local _na,_nb=_s(_f0,40)
_nb:Destroy()
local b=Instance.new("TextButton")
b.Size=UDim2.new(1,-16,0,28)
b.Position=UDim2.fromOffset(8,6)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=13
b.TextColor3=Color3.new(1,1,1)
b.Text=_m8
b.Parent=_na
Instance.new("UICorner",b).CornerRadius=UDim.new(0,8)
b.MouseButton1Click:Connect(function()_m9(b)end)
return b
end
local _gd
_gd=_gc("Abrir PlayerList",function()
_mV()
_c.Visible=not _c.Visible
if _c.Visible then
_d9()
end
_gd.Text=_c.Visible and"Fechar PlayerList"or"Abrir PlayerList"
end)
_r.ownerPanelClosed=function()
_gd.Text="Abrir PlayerList"
end
_gc("Fugir da prisao",function()
_m7()
end)
_gc("Salvar posicao de fuga (onde voce esta)",function()
local _jG=_b.Character
local _jH=_jG and _jG:FindFirstChild("HumanoidRootPart")
if _jH then
_c8=_jH.CFrame
_c9("Posicao de fuga salva!",true)
else
_c9("Personagem nao encontrado",false)
end
end)
local _nc="rbxassetid://5924183835"
local _nd={"AK-47","Remington 870","M9","M700","M4A1","FAL","MP5","Revolver"}
local _ge=false
local _ef={}
local function _gf(_eg)
if not _eg or not _eg:IsA("Tool")then return end
if not table.find(_nd,_eg.Name)then return end
local _jI=_eg:FindFirstChild("Handle")
local _da=_jI and _jI:FindFirstChild("ShootSound")
if not _da then return end
if _ef[_da]==nil then
_ef[_da]=_da.SoundId
end
_da.SoundId=_nc
end
local function _jJ()
local _jK=_b.Character
if _jK then
for _,_ne in ipairs(_jK:GetChildren())do
_gf(_ne)
end
end
local _jL=_b:FindFirstChild("Backpack")
if _jL then
for _,_nf in ipairs(_jL:GetChildren())do
_gf(_nf)
end
end
end
local function _jM()
for _gg,id in pairs(_ef)do
if _gg and _gg.Parent then
_gg.SoundId=id
end
end
_ef={}
end
local function _eh(_jN)
if not _jN then return end
_d(_jN.ChildAdded:Connect(function(_ng)
if _ge then
task.wait(0.05)
_gf(_ng)
end
end))
end
_eh(_b:FindFirstChild("Backpack"))
if _b.Character then
_eh(_b.Character)
end
_d(_b.CharacterAdded:Connect(function(_nh)
_eh(_nh)
task.spawn(function()
local _ni=_b:WaitForChild("Backpack",5)
_eh(_ni)
if _ge then
task.wait(0.4)
_jJ()
end
end)
end))
_e(_f0,"Som do tiro: Dart Gun",function(v)
_ge=v
if v then
_jJ()
else
_jM()
end
end)
_r.ownerCleanup=function()
pcall(_ea)
pcall(_jM)
if _c then pcall(function()_c:Destroy()end)end
end
end)
if#_d0>0 then
local _jO=table.concat(_d0,"\n")
_he("Erro no menu: ".._d0[1])
if setclipboard then pcall(setclipboard,_jO)end
local _R=Instance.new("TextLabel")
_R.Size=UDim2.new(1,-24,1,-(_bc+16))
_R.Position=UDim2.fromOffset(12,_bc+8)
_R.BackgroundTransparency=1
_R.Font=Enum.Font.GothamMedium
_R.TextSize=12
_R.TextWrapped=true
_R.TextXAlignment=Enum.TextXAlignment.Left
_R.TextYAlignment=Enum.TextYAlignment.Top
_R.TextColor3=Color3.fromRGB(200,30,60)
_R.ZIndex=5
_R.Text="Erro ao montar o menu (ja copiado):\n".._jO
_R.Parent=_g
end
_iL("Main")
if _r.autoloadEnabled and _r.load and _r.autoloadEnabled()then
pcall(_r.load,true)
end
local _j=Instance.new("TextButton")
_j.Name="OpenButton"
_j.Size=UDim2.fromOffset(42,42)
_j.BackgroundColor3=_m
_j.Font=Enum.Font.GothamBold
_j.TextSize=28
_j.TextColor3=Color3.new(1,1,1)
_j.Text="+"
_j.AutoButtonColor=false
_j.Visible=false
_j.Parent=_q
Instance.new("UICorner",_j).CornerRadius=UDim.new(1,0)
local _gh=Instance.new("UIStroke")
_gh.Color=Color3.new(1,1,1)
_gh.Thickness=1.2
_gh.Parent=_j
local function _gi(_nj)
if _nj then
_g.Position=_j.Position
_fz.Scale=0.9
_g.Visible=true
_j.Visible=false
_cF:Create(
_fz,
TweenInfo.new(0.2,Enum.EasingStyle.Back,Enum.EasingDirection.Out),
{Scale=1}
):Play()
else
_j.Position=_g.Position
_g.Visible=false
_j.Visible=true
end
end
local function _nk()
_gi(not _g.Visible)
end
_3.MouseButton1Click:Connect(function()
_gi(false)
end)
do
local _ei,_ej,_jP,_db=false,false,nil,nil
_j.InputBegan:Connect(function(_gj)
if _gj.UserInputType==Enum.UserInputType.MouseButton1
or _gj.UserInputType==Enum.UserInputType.Touch then
_ei=true
_ej=false
_jP=_gj.Position
_db=_j.Position
end
end)
_d(_F.InputChanged:Connect(function(_gk)
if _ei and(_gk.UserInputType==Enum.UserInputType.MouseMovement
or _gk.UserInputType==Enum.UserInputType.Touch)then
local _gl=_gk.Position-_jP
if _gl.Magnitude>6 then _ej=true end
if _ej then
_j.Position=UDim2.new(
_db.X.Scale,_db.X.Offset+_gl.X,
_db.Y.Scale,_db.Y.Offset+_gl.Y
)
end
end
end))
_d(_F.InputEnded:Connect(function(_jQ)
if _ei and(_jQ.UserInputType==Enum.UserInputType.MouseButton1
or _jQ.UserInputType==Enum.UserInputType.Touch)then
_ei=false
if not _ej then
_gi(true)
end
end
end))
end
do
local _gm,_jR,_dc=false,nil,nil
_d(_y.InputBegan:Connect(function(_gn)
if _cU then return end
if _gn.UserInputType==Enum.UserInputType.MouseButton1
or _gn.UserInputType==Enum.UserInputType.Touch then
_gm=true
_jR=_gn.Position
_dc=_g.Position
end
end))
_d(_F.InputChanged:Connect(function(_go)
if _gm and(_go.UserInputType==Enum.UserInputType.MouseMovement
or _go.UserInputType==Enum.UserInputType.Touch)then
local _jS=_go.Position-_jR
_g.Position=UDim2.new(
_dc.X.Scale,_dc.X.Offset+_jS.X,
_dc.Y.Scale,_dc.Y.Offset+_jS.Y
)
end
end))
_d(_F.InputEnded:Connect(function(_jT)
if _jT.UserInputType==Enum.UserInputType.MouseButton1
or _jT.UserInputType==Enum.UserInputType.Touch then
_gm=false
end
end))
end
_d(_F.InputBegan:Connect(function(_nl,_nm)
if _nm then return end
if _nl.KeyCode==Enum.KeyCode.RightShift then
_nk()
end
end))
_bp.KilluaHubCleanup=function()
_a.ESP=false
_a.Aimbot=false
_a.Autoshoot=false
_a.AutoReload=false
_a.InfJump=false
_a.Noclip=false
_a.SwapWeapons=false
_a.Speed=false
_bp.KilluaAimToken=nil
_o=nil
_bL=nil
_a.Fly=false
pcall(_ft)
pcall(_h8)
if _r.ownerCleanup then pcall(_r.ownerCleanup)end
pcall(_iw)
pcall(_im)
for _,c in ipairs(_eD)do
pcall(function()c:Disconnect()end)
end
_eD={}
_g5()
pcall(function()_q:Destroy()end)
end
end,_gs)
if not _nn then
_gp(_no)
end
