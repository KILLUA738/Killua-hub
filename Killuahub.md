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
local function _gh(_gi)
pcall(function()
local _gj="Killua Hub - erro:\n"..tostring(_gi)
if setclipboard then pcall(setclipboard,_gj)end
pcall(function()
game:GetService("StarterGui"):SetCore("SendNotification",{
Title="Killua Hub - erro",
Text=string.sub(tostring(_gi),1,200),
Duration=20,
})
end)
local _jH=game:GetService("Players").LocalPlayer
local _bi=Instance.new("ScreenGui")
_bi.Name="KilluaError"
_bi.ResetOnSpawn=false
_bi.IgnoreGuiInset=true
_bi.DisplayOrder=2000
local _jI=pcall(function()
_bi.Parent=_jH:WaitForChild("PlayerGui")
end)
if not _jI or not _bi.Parent then
_bi.Parent=game:GetService("CoreGui")
end
local _bj=Instance.new("Frame")
_bj.Size=UDim2.new(0.92,0,0.55,0)
_bj.Position=UDim2.new(0.04,0,0.2,0)
_bj.BackgroundColor3=Color3.fromRGB(28,10,20)
_bj.BorderSizePixel=0
_bj.Parent=_bi
Instance.new("UICorner",_bj).CornerRadius=UDim.new(0,12)
local _eg=Instance.new("UIStroke")
_eg.Color=Color3.fromRGB(255,70,100)
_eg.Thickness=2
_eg.Parent=_bj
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
_S.Text=_gj.."\n\n(ja copiado para a area de transferencia)"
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
local function _gk(e)
if debug and debug.traceback then return debug.traceback(tostring(e),2)end
return tostring(e)
end
local _gl=false
local _eh=false
do
local _jJ="KILLUA_LINDO6742"
local _gm="KEY_ADMIN"
local _gn="OWNER_KEY67"
local _cc="KilluaHub_key.txt"
local function _jK()
local _jL=game:GetService("Players")
local _jM=game:GetService("CoreGui")
local _C=game:GetService("TweenService")
local lp=_jL.LocalPlayer
local function _go(_jN)
local t=string.upper(tostring(_jN or""))
t=t:gsub("[^%w_]","")
return t
end
local function _gp(k)
return k==_jJ or k==_gm or k==_gn
end
local function _gq()
pcall(function()
if delfile and isfile then
if isfile(_cc)then delfile(_cc)end
elseif writefile then
writefile(_cc,"")
end
end)
end
local _ei=""
if isfile and readfile then
pcall(function()
if isfile(_cc)then
_ei=_go(readfile(_cc))
end
end)
end
local _gr=_gp(_ei)
local _K=Color3.fromRGB(105,40,200)
local _gs=Color3.fromRGB(70,35,175)
local _dc=Color3.fromRGB(165,45,170)
local _cd=Color3.fromRGB(255,255,255)
local _gt=Color3.fromRGB(32,16,70)
local _cv=Color3.fromRGB(110,95,150)
local _gu=Color3.fromRGB(150,140,180)
local _jO=Color3.fromRGB(20,140,80)
local _jP=Color3.fromRGB(205,30,80)
local _T=Instance.new("ScreenGui")
_T.Name="KilluaKey"
_T.ResetOnSpawn=false
_T.IgnoreGuiInset=true
_T.DisplayOrder=1000
local _jQ=pcall(function()
_T.Parent=lp:WaitForChild("PlayerGui")
end)
if not _jQ or not _T.Parent then
_T.Parent=_jM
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
local _dd=Instance.new("UIStroke")
_dd.Color=_K
_dd.Thickness=8
_dd.Transparency=0.82
_dd.Parent=_bC
local _de=Instance.new("UIScale")
_de.Scale=0.88
_de.Parent=_bC
local _h=Instance.new("Frame")
_h.AnchorPoint=Vector2.new(0.5,0.5)
_h.Position=UDim2.fromScale(0.5,0.5)
_h.Size=UDim2.fromOffset(340,332)
_h.BackgroundColor3=Color3.fromRGB(255,255,255)
_h.BorderSizePixel=0
_h.Active=true
_h.Parent=_T
Instance.new("UICorner",_h).CornerRadius=UDim.new(0,22)
local _ej=Instance.new("UIGradient")
_ej.Rotation=90
_ej.Color=ColorSequence.new(Color3.fromRGB(255,255,255),Color3.fromRGB(238,232,252))
_ej.Parent=_h
local _df=Instance.new("UIScale")
_df.Scale=0.88
_df.Parent=_h
local _dg=Instance.new("UIStroke")
_dg.Thickness=2.5
_dg.Color=_cd
_dg.Parent=_h
local _ek=Instance.new("UIGradient")
_ek.Color=ColorSequence.new({
ColorSequenceKeypoint.new(0,_K),
ColorSequenceKeypoint.new(0.35,_dc),
ColorSequenceKeypoint.new(0.7,_gs),
ColorSequenceKeypoint.new(1,_K),
})
_ek.Parent=_dg
_C:Create(_ek,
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
local _el=Instance.new("UIGradient")
_el.Rotation=45
_el.Color=ColorSequence.new(_K,_dc)
_el.Parent=_bl
local _bD=Instance.new("TextLabel")
_bD.Size=UDim2.fromScale(1,1)
_bD.BackgroundTransparency=1
_bD.Font=Enum.Font.GothamBold
_bD.TextSize=32
_bD.TextColor3=_cd
_bD.Text="K"
_bD.Parent=_bl
local _dh=Instance.new("UIStroke")
_dh.Color=Color3.fromRGB(90,30,170)
_dh.Thickness=1.5
_dh.Transparency=0.4
_dh.Parent=_bD
local _bm=Instance.new("TextLabel")
_bm.Size=UDim2.new(1,0,0,30)
_bm.Position=UDim2.fromOffset(0,88)
_bm.BackgroundTransparency=1
_bm.Font=Enum.Font.GothamBold
_bm.TextSize=24
_bm.TextColor3=_gt
_bm.Text="KILLUA HUB"
_bm.Parent=_h
local _di=Instance.new("UIStroke")
_di.Color=_K
_di.Thickness=2
_di.Transparency=1
_di.Parent=_bm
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
_k.TextColor3=_gt
_k.PlaceholderText="Cole sua key aqui"
_k.PlaceholderColor3=_gu
_k.Text=""
_k.ClearTextOnFocus=false
_k.TextXAlignment=Enum.TextXAlignment.Left
_k.Parent=_bn
_k.Focused:Connect(function()
_C:Create(_ce,TweenInfo.new(0.15),{Color=_gs,Transparency=0}):Play()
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
_D.TextColor3=_dc
_D.Text="Usar outra key"
_D.TextXAlignment=Enum.TextXAlignment.Right
_D.Visible=_gr
_D.Parent=_h
local _u=Instance.new("TextButton")
_u.Position=UDim2.fromOffset(20,240)
_u.Size=UDim2.new(1,-40,0,44)
_u.BackgroundColor3=_cd
_u.Text=""
_u.AutoButtonColor=false
_u.Parent=_h
Instance.new("UICorner",_u).CornerRadius=UDim.new(0,13)
local _em=Instance.new("UIGradient")
_em.Rotation=0
_em.Color=ColorSequence.new(_K,_dc)
_em.Parent=_u
local _en=Instance.new("UIScale")
_en.Parent=_u
local _bH=Instance.new("TextLabel")
_bH.Size=UDim2.fromScale(1,1)
_bH.BackgroundTransparency=1
_bH.Font=Enum.Font.GothamBold
_bH.TextSize=16
_bH.TextColor3=_cd
_bH.Text="ENTRAR"
_bH.Parent=_u
local _dj=Instance.new("UIStroke")
_dj.Color=Color3.fromRGB(80,20,150)
_dj.Thickness=1.2
_dj.Transparency=0.5
_dj.Parent=_bH
_u.MouseButton1Down:Connect(function()
_C:Create(_en,TweenInfo.new(0.08),{Scale=0.96}):Play()
end)
local function _gv()
_C:Create(_en,TweenInfo.new(0.12),{Scale=1}):Play()
end
_u.MouseButton1Up:Connect(_gv)
_u.MouseLeave:Connect(_gv)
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
_bI.TextColor3=_gu
_bI.Text="feito por killua_ds22"
_bI.Parent=_h
local function _cf(_jR,_gw)
_L.Text=_jR
if _gw=="good"then
_L.TextColor3=_jO
elseif _gw=="bad"then
_L.TextColor3=_jP
else
_L.TextColor3=_cv
end
end
_C:Create(_bk,TweenInfo.new(0.3),{BackgroundTransparency=0.5}):Play()
_C:Create(_df,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Scale=1}):Play()
_C:Create(_de,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Scale=1}):Play()
local _cx=nil
local _eo=false
local _dk=false
local function _gx()
local _cy=_h.Position
for _,dx in ipairs({-9,9,-6,6,-3,3,0})do
_h.Position=UDim2.new(_cy.X.Scale,_cy.X.Offset+dx,_cy.Y.Scale,_cy.Y.Offset)
task.wait(0.035)
end
_h.Position=_cy
end
local function _ep(_jS)
if _eo or _cx~=nil then return end
_dk=false
local _cz=_go(_k.Text)
if _cz==""then
_cf("Digite sua key","bad")
_gx()
return
end
if _gp(_cz)then
_eo=true
_eh=(_cz==_gn)
_gl=(_cz==_gm)or _eh
if _cw then
if writefile then pcall(writefile,_cc,_cz)end
else
_gq()
end
_cf(_jS and"Key salva aceita! Entrando..."or"Key correta! Carregando...","good")
task.wait(0.55)
_C:Create(_df,TweenInfo.new(0.25,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Scale=0.9}):Play()
_C:Create(_de,TweenInfo.new(0.25,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Scale=0.9}):Play()
_C:Create(_bk,TweenInfo.new(0.25),{BackgroundTransparency=1}):Play()
task.wait(0.28)
_cx=true
else
_cf("Key invalida","bad")
_gx()
end
end
_u.MouseButton1Click:Connect(function()_ep(false)end)
_k.FocusLost:Connect(function(_jT)
if _jT then _ep(false)end
end)
_U.MouseButton1Click:Connect(function()
if not _eo then _cx=false end
end)
_D.MouseButton1Click:Connect(function()
_dk=false
_gq()
_k.Text=""
_D.Visible=false
_cf("Key salva removida. Digite a nova key","info")
end)
if _gr then
_k.Text=_ei
_dk=true
_cf("Key salva encontrada. Entrando...","info")
task.delay(1.4,function()
if _dk then _ep(true)end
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
local _jU,_gy=xpcall(_jK,_gk)
if not _jU then
_gh("Tela de key: "..tostring(_gy))
return
end
if not _gy then
return
end
end
do
local _eq=nil
local function _jV()
local _jW=game:GetService("Players")
local _V=game:GetService("TweenService")
local _jX=game:GetService("CoreGui")
local lp=_jW.LocalPlayer
local _cA=Color3.fromRGB(170,70,255)
local _cB=Color3.fromRGB(255,255,255)
local _gz=Color3.fromRGB(190,170,225)
local _v=Instance.new("ScreenGui")
_v.Name="KilluaIntro"
_v.ResetOnSpawn=false
_v.IgnoreGuiInset=true
_v.DisplayOrder=1001
local _jY=pcall(function()
_v.Parent=lp:WaitForChild("PlayerGui")
end)
if not _jY or not _v.Parent then
_v.Parent=_jX
end
_eq=_v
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
local _er=true
local _bR=Instance.new("Frame")
_bR.Size=UDim2.fromScale(1,1)
_bR.BackgroundColor3=Color3.fromRGB(255,255,255)
_bR.BackgroundTransparency=1
_bR.BorderSizePixel=0
_bR.Parent=fx
local _jZ=Color3.fromRGB(255,120,220)
local _gA={
_cA,_jZ,_cB,Color3.fromRGB(200,170,255),Color3.fromRGB(140,90,255),
}
local function _es()
local _et=math.random()<0.35
local _gB=_et and math.random(9,20)or math.random(3,9)
local _gC=_gA[math.random(1,#_gA)]
local _gD=math.random()
local _gE=0.72+math.random()*0.4
local p=Instance.new("Frame")
p.AnchorPoint=Vector2.new(0.5,0.5)
p.Size=UDim2.fromOffset(_gB,_gB)
p.Position=UDim2.fromScale(_gD,_gE)
p.BackgroundColor3=_gC
p.BackgroundTransparency=_et and 1 or 0.2
p.BorderSizePixel=0
p.Parent=fx
Instance.new("UICorner",p).CornerRadius=UDim.new(1,0)
local _eu=1.6+math.random()*1.4
local _gF={
Position=UDim2.fromScale(_gD+(math.random()-0.5)*0.14,_gE-0.55-math.random()*0.3),
}
if _et then
local st=Instance.new("UIStroke")
st.Color=_gC
st.Thickness=1.5
st.Transparency=0.15
st.Parent=p
_V:Create(st,TweenInfo.new(_eu),{Transparency=1}):Play()
else
_gF.BackgroundTransparency=1
end
_V:Create(p,TweenInfo.new(_eu,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),_gF):Play()
task.delay(_eu+0.05,function()
p:Destroy()
end)
end
local function _j0(x0,y0,x1,y1,_gG)
local _ev={}
local function _gH(a,b,th,_j1,_j2)
local d=b-a
local f=Instance.new("Frame")
f.AnchorPoint=Vector2.new(0.5,0.5)
f.Position=UDim2.fromOffset((a.X+b.X)/2,(a.Y+b.Y)/2)
f.Size=UDim2.fromOffset(d.Magnitude+2,th)
f.Rotation=math.deg(math.atan2(d.Y,d.X))
f.BackgroundColor3=_j1
f.BackgroundTransparency=_j2
f.BorderSizePixel=0
f.Parent=fx
table.insert(_ev,f)
end
local function _gI(a,b,_ew,_j3,th)
local _ex=a
for i=1,_ew do
local t=i/_ew
local pt=Vector2.new(a.X+(b.X-a.X)*t,a.Y+(b.Y-a.Y)*t)
if i<_ew then
pt=pt+Vector2.new((math.random()-0.5)*_j3,0)
end
_gH(_ex,pt,th*4,_cA,0.72)
_gH(_ex,pt,th,_cB,0)
_ex=pt
end
end
_gI(Vector2.new(x0,y0),Vector2.new(x1,y1),9,80,_gG)
local bx=x0+(x1-x0)*0.45
local by=y0+(y1-y0)*0.45
local _j4=(math.random()<0.5)and-1 or 1
_gI(Vector2.new(bx,by),Vector2.new(bx+_j4*90,by+110),4,40,_gG*0.6)
task.delay(0.1,function()
for _,f in ipairs(_ev)do
_V:Create(f,TweenInfo.new(0.22),{BackgroundTransparency=1}):Play()
end
end)
task.delay(0.4,function()
for _,f in ipairs(_ev)do
f:Destroy()
end
end)
end
local function _j5()
local _cC=fx.AbsoluteSize
if _cC.X<10 then
local _gJ=workspace.CurrentCamera
_cC=_gJ and _gJ.ViewportSize or Vector2.new(800,400)
end
local x0=_cC.X*(0.15+math.random()*0.7)
local x1=_cC.X*0.5+(math.random()-0.5)*240
local y1=_cC.Y*0.5+(math.random()-0.5)*60
_j0(x0,-10,x1,y1,2.5)
_bR.BackgroundTransparency=0.82
_V:Create(_bR,TweenInfo.new(0.3),{BackgroundTransparency=1}):Play()
end
local function _j6()
task.spawn(function()
for _=1,26 do
_es()
end
while _er and _v.Parent do
_es()
_es()
task.wait(0.06)
end
end)
task.spawn(function()
for _,_j7 in ipairs({0.5,0.8,0.85,0.8})do
task.wait(_j7)
if not(_er and _v.Parent)then return end
_j5()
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
_W.TextColor3=_gz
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
_E.TextColor3=_gz
_E.TextTransparency=1
_E.Text="Iniciando..."
_E.Parent=_ba
local _gK={
{_cg,"Transparency",0},
{_M,"TextTransparency",0},
{_cE,"Transparency",0.35},
{_X,"BackgroundTransparency",0},
{_ch,"Transparency",0},
{_bJ,"BackgroundTransparency",0},
{_E,"TextTransparency",0},
}
local function _gL(_j8,_j9,_ka)
for _,_ey in ipairs(_j8)do
local _kb=_ka and 1 or _ey[3]
_V:Create(_ey[1],TweenInfo.new(_j9),{[_ey[2]]=_kb}):Play()
end
end
_V:Create(_bQ,TweenInfo.new(0.35),{BackgroundTransparency=0.2}):Play()
_gL(_gK,0.35,false)
_j6()
task.wait(0.4)
_V:Create(_cg,
TweenInfo.new(0.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut,-1,true),
{Thickness=4.5}):Play()
local _gM="KILLUA HUB"
for i=1,#_gM do
_M.Text=string.sub(_gM,1,i)
task.wait(0.07)
end
_V:Create(_W,TweenInfo.new(0.4),{TextTransparency=0}):Play()
_V:Create(_bJ,
TweenInfo.new(1.5,Enum.EasingStyle.Quad,Enum.EasingDirection.InOut),
{Size=UDim2.fromScale(1,1)}):Play()
for _,_kc in ipairs({"Carregando modulos...","Preparando menu...","Quase la..."})do
_E.Text=_kc
task.wait(0.55)
end
_E.Text="Pronto!"
_E.TextColor3=_cB
task.wait(0.35)
_er=false
_gL(_gK,0.5,true)
_V:Create(_W,TweenInfo.new(0.5),{TextTransparency=1}):Play()
_V:Create(_bQ,TweenInfo.new(0.5),{BackgroundTransparency=1}):Play()
task.wait(0.6)
_v:Destroy()
end
local _gN=false
task.spawn(function()
pcall(_jV)
_gN=true
end)
local t0=os.clock()
while not _gN and os.clock()-t0<6 do
task.wait(0.05)
end
if _eq then
pcall(function()_eq:Destroy()end)
end
end
local _m1,_m2=xpcall(function()
local _Y=game:GetService("Players")
local _Z=game:GetService("RunService")
local _F=game:GetService("UserInputService")
local _cF=game:GetService("TweenService")
local _kd=game:GetService("CoreGui")
local _b=_Y.LocalPlayer
local _gO=workspace.CurrentCamera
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
local _ez={}
local _bq={}
local function _e(_gP)
table.insert(_ez,_gP)
return _gP
end
local _q=Instance.new("ScreenGui")
_q.Name="KilluaHub"
_q.ResetOnSpawn=false
_q.IgnoreGuiInset=true
_q.DisplayOrder=999
local _ke=pcall(function()
_q.Parent=_b:WaitForChild("PlayerGui")
end)
if not _ke or not _q.Parent then
_q.Parent=_kd
end
local _N=Instance.new("Frame")
_N.Name="FOV"
_N.AnchorPoint=Vector2.new(0.5,0.5)
_N.Position=UDim2.fromScale(0.5,0.5)
_N.Size=UDim2.fromOffset(_a.FOV*2,_a.FOV*2)
_N.BackgroundTransparency=1
_N.Visible=false
_N.Parent=_q
local _gQ=Instance.new("UICorner")
_gQ.CornerRadius=UDim.new(1,0)
_gQ.Parent=_N
local _bS=Instance.new("UIStroke")
_bS.Color=Color3.fromRGB(0,255,80)
_bS.Thickness=2
_bS.Parent=_N
local function _eA()
_N.Size=UDim2.fromOffset(_a.FOV*2,_a.FOV*2)
end
local function _gR()
if _F:GetLastInputType()==Enum.UserInputType.Touch then
local vp=workspace.CurrentCamera.ViewportSize
return Vector2.new(vp.X/2,vp.Y/2)
end
return _F:GetMouseLocation()
end
local function _br(_gS)
local _dl=_bq[_gS]
if _dl then
pcall(function()_dl.box:Destroy()end)
pcall(function()_dl.name:Destroy()end)
pcall(function()_dl.line:Destroy()end)
_bq[_gS]=nil
end
end
local function _gT(_bs)
if _bs==_b then return end
local _cH=_bs.Character
if not _cH then return end
local _eB=_cH:FindFirstChild("HumanoidRootPart")
local _gU=_cH:FindFirstChild("Head")
if not _eB or not _gU then return end
local _cI=_cH:FindFirstChildOfClass("Humanoid")
if _cI and _cI.Health<=0 then
_br(_bs)
return
end
_br(_bs)
local _dm=_bs.TeamColor.Color
local _bK=Instance.new("BillboardGui")
_bK.Size=UDim2.new(4,0,5.6,0)
_bK.AlwaysOnTop=true
_bK.MaxDistance=1500
_bK.Adornee=_eB
_bK.Enabled=_a.ESP and _a.ESPBox
_bK.Parent=_q
local _cJ=Instance.new("Frame")
_cJ.Size=UDim2.fromScale(1,1)
_cJ.BackgroundTransparency=1
_cJ.BorderSizePixel=0
_cJ.Parent=_bK
local _dn=Instance.new("UIStroke")
_dn.Color=_dm
_dn.Thickness=1.5
_dn.Parent=_cJ
local _bt=Instance.new("BillboardGui")
_bt.Size=UDim2.fromOffset(90,14)
_bt.StudsOffset=Vector3.new(0,2.2,0)
_bt.AlwaysOnTop=true
_bt.MaxDistance=800
_bt.Adornee=_gU
_bt.Enabled=_a.ESP and _a.ESPName
_bt.Parent=_q
local _bu=Instance.new("TextLabel")
_bu.Size=UDim2.fromScale(1,1)
_bu.BackgroundTransparency=1
_bu.Font=Enum.Font.GothamBold
_bu.TextSize=8
_bu.TextColor3=_dm
_bu.TextStrokeTransparency=0.5
_bu.Text=_bs.Name
_bu.Parent=_bt
local _bT=Instance.new("Frame")
_bT.AnchorPoint=Vector2.new(0.5,0.5)
_bT.BackgroundColor3=_dm
_bT.BorderSizePixel=0
_bT.Size=UDim2.fromOffset(0,1.5)
_bT.Visible=false
_bT.Parent=_q
_bq[_bs]={
char=_cH,
root=_eB,
hum=_cI,
color=_dm,
text=_bs.Name,
box=_bK,
boxStroke=_dn,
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
local function _gV()
if not _a.ESP then return end
for _gW in pairs(_bq)do
if not _gW.Parent then _br(_gW)end
end
for _,_cK in ipairs(_Y:GetPlayers())do
if _cK~=_b then
local _eC=_bq[_cK]
local _eD=_cK.Character
if _eD and(not _eC or _eC.char~=_eD)then
_gT(_cK)
elseif not _eD and _eC then
_br(_cK)
end
end
end
end
local function _gX()
for _kf in pairs(_bq)do
_br(_kf)
end
end
local function _do()
for _,_eE in pairs(_bq)do
_eE.box.Enabled=_a.ESP and _a.ESPBox
_eE.name.Enabled=_a.ESP and _a.ESPName
if not(_a.ESP and _a.ESPLine)then
_eE.line.Visible=false
end
end
end
local function _gY(_ci)
if _ci==_b then return end
_e(_ci.CharacterAdded:Connect(function(_eF)
task.spawn(function()
if not _eF:WaitForChild("HumanoidRootPart",5)then return end
if not _eF:WaitForChild("Head",5)then return end
if _a.ESP and _ci.Character==_eF then
_gT(_ci)
end
end)
end))
_e(_ci.CharacterRemoving:Connect(function()
_br(_ci)
end))
end
for _,_kg in ipairs(_Y:GetPlayers())do
_gY(_kg)
end
_e(_Y.PlayerAdded:Connect(_gY))
_e(_Y.PlayerRemoving:Connect(_br))
local _dp,_dq=0,0
_e(_Z.Heartbeat:Connect(function(dt)
if not _a.ESP then return end
_dq=_dq+dt
if _dq>=2 then
_dq=0
_gV()
end
_dp=_dp+dt
if _dp<0.5 then return end
_dp=0
local _gZ=_b.Character
local _g0=_gZ and _gZ:FindFirstChild("HumanoidRootPart")
for _eG,_w in pairs(_bq)do
local _g1=_w.hum
if _g1 and _g1.Health<=0 then
_br(_eG)
else
local _cL=_eG.TeamColor.Color
if _cL~=_w.color then
_w.color=_cL
_w.label.TextColor3=_cL
_w.boxStroke.Color=_cL
_w.line.BackgroundColor3=_cL
end
if _a.ESPName and _g0 and _w.root.Parent then
local _cj=_w.hum
if not _cj or not _cj.Parent then
_cj=_w.char:FindFirstChildOfClass("Humanoid")
_w.hum=_cj
end
if _cj then
local _kh=math.floor((_w.root.Position-_g0.Position).Magnitude)
local _eH=string.format("%s [%dm] %d HP",_eG.Name,_kh,math.floor(_cj.Health))
if _eH~=_w.text then
_w.text=_eH
_w.label.Text=_eH
end
end
end
end
end
end))
_e(_Z.RenderStepped:Connect(function()
if not(_a.ESP and _a.ESPLine)then return end
local _eI=workspace.CurrentCamera
if not _eI then return end
local vp=_eI.ViewportSize
local _g2=Vector2.new(vp.X/2,vp.Y)
for _,_ck in pairs(_bq)do
local _g3=_ck.root
local _eJ=false
if _g3.Parent then
local _eK=_eI:WorldToViewportPoint(_g3.Position)
if _eK.Z>0 then
local _g4=Vector2.new(_eK.X,_eK.Y)
local _eL=_g4-_g2
local _g5=(_g4+_g2)/2
_ck.line.Size=UDim2.fromOffset(_eL.Magnitude,1.5)
_ck.line.Position=UDim2.fromOffset(_g5.X,_g5.Y)
_ck.line.Rotation=math.deg(math.atan2(_eL.Y,_eL.X))
_eJ=true
end
end
if _ck.line.Visible~=_eJ then
_ck.line.Visible=_eJ
end
end
end))
local _o=nil
local _bL=nil
local _ki=1.5
local _eM=false
local function _eN(_kj,_kk,_kl)
_eM=true
local ok,_km=pcall(workspace.Raycast,workspace,_kj,_kk,_kl)
_eM=false
if ok then return _km end
return nil
end
local function _g6(_kn)
pcall(function()
game:GetService("StarterGui"):SetCore("SendNotification",{
Title="Killua Hub",
Text=_kn,
Duration=7,
})
end)
end
local _eO=RaycastParams.new()
_eO.FilterType=Enum.RaycastFilterType.Exclude
local function _ko(_m3,_eP)
if not _eP then return false end
local _g7=_eP:FindFirstChild("HumanoidRootPart")
local _eQ=_b.Character
local _g8=_eQ and _eQ:FindFirstChild("HumanoidRootPart")
if not _g7 or not _g8 then return false end
local _g9=_g7.Position
local _kp=_g8.Position-_g9
_eO.FilterDescendantsInstances={_eQ,_eP}
local _kq=_eN(_g9,_kp,_eO)
return _kq==nil
end
local function _ha(_kr,_ks)
local n=string.lower(_ks.Name)
for _,_kt in ipairs(_kr)do
if string.lower(_kt)==n then return true end
end
return false
end
local _eR={}
local function _ku(_dr)
local _hb=_eR[_dr.UserId]
if _hb~=nil then return _hb end
local ok,_kv=pcall(function()return _b:IsFriendsWith(_dr.UserId)end)
_eR[_dr.UserId]=ok and _kv or false
return _eR[_dr.UserId]
end
local function _kw(_0)
if not _0 or _0==_b then return false end
local _cl=_0.Character
if not _cl then return false end
local _ds=_cl:FindFirstChildOfClass("Humanoid")
local _kx=_cl:FindFirstChild("HumanoidRootPart")
if not _ds or _ds.Health<=0 or not _kx then return false end
if _a.FriendCheck and _ku(_0)then return false end
if _a.TeamCheck and _0.Team~=nil and _0.Team==_b.Team then
return false
end
if#_a.IgnoreTargets>0 and _ha(_a.IgnoreTargets,_0)then
return false
end
if _0.Team~=nil and _a.TargetTeams[_0.Team.Name]==false then
return false
end
if _a.HostileCheck or _a.TrespassCheck then
local _hc=_b.Team and _b.Team.Name
local _ky=_0.Team and _0.Team.Name
if(_hc=="Guards"or _hc=="Criminals")and _ky=="Inmates"then
local _hd=_cl:GetAttribute("Hostile")
local _he=_cl:GetAttribute("Trespassing")
if _a.HostileCheck and _a.TrespassCheck then
if not _hd and not _he then return false end
elseif _a.HostileCheck then
if not _hd then return false end
elseif _a.TrespassCheck then
if not _he then return false end
end
end
end
if _a.ForceFieldCheck and _cl:FindFirstChildOfClass("ForceField")then
return false
end
if _a.IgnoreDowned then
local st=_ds:GetState()
if _ds.PlatformStand
or st==Enum.HumanoidStateType.FallingDown
or st==Enum.HumanoidStateType.Ragdoll
or st==Enum.HumanoidStateType.Physics then
return false
end
end
return true
end
local _hf={"Head","Torso","Left Arm","Right Arm","Left Leg","Right Leg","HumanoidRootPart"}
local _hg="HumanoidRootPart"
task.spawn(function()
while _bp.KilluaAimToken==_cG do
if _a.TargetPart=="Random"then
_hg=_hf[math.random(1,#_hf)]
end
task.wait(0.5)
end
end)
local function _kz(_eS)
local _hh=_a.TargetPart=="Random"and _hg or _a.TargetPart
return _eS:FindFirstChild(_hh)
or(_hh=="Torso"and _eS:FindFirstChild("UpperTorso"))
or _eS:FindFirstChild("HumanoidRootPart")
end
local function _hi(_kA,_kB)
local sp,on=_gO:WorldToViewportPoint(_kA.Position)
return on,(Vector2.new(sp.X,sp.Y)-_kB).Magnitude
end
local function _kC()
local _hj=_b.Character and _b.Character:FindFirstChild("HumanoidRootPart")
if not _hj then return nil end
_gO=workspace.CurrentCamera
local _hk=_gR()
local _hl=#_a.TargetOnPlayer>0
local _hm,_hn=nil,math.huge
for _,_eT in ipairs(_Y:GetPlayers())do
if(not _hl or _ha(_a.TargetOnPlayer,_eT))and _kw(_eT)then
local _ho=_eT.Character
local _cm=_kz(_ho)
if _cm then
local _eU=(_cm.Position-_hj.Position).Magnitude
if _eU<=_a.AimDist then
local _cn=nil
if _hl then
local on,d=_hi(_cm,_hk)
if on then _cn=d end
elseif _a.AimMode=="Distance"then
_cn=_eU
else
local on,d=_hi(_cm,_hk)
if on and d<=_a.FOV then _cn=_eU end
end
if _cn and _cn<_hn then
if not _a.WallCheck or _ko(_cm,_ho)then
_hm,_hn=_cm,_cn
end
end
end
end
end
end
return _hm
end
task.spawn(function()
while _bp.KilluaAimToken==_cG do
if _a.Aimbot then
local ok,_kD=pcall(_kC)
_o=ok and _kD or nil
else
_o=nil
end
task.wait(0.1)
end
end)
_e(_Z.RenderStepped:Connect(function(dt)
_N.Visible=_a.Aimbot and _a.FOVEnabled
if _a.Aimbot then
local c=_gR()
_N.Position=UDim2.fromOffset(c.X,c.Y)
end
if _a.Aimbot and _o and _o.Parent then
local _dt=_o.Position
if _a.Predict then
local _hp=_o.Parent:FindFirstChild("HumanoidRootPart")
if _hp then
_dt=_dt+_hp.AssemblyLinearVelocity*_a.Lead
end
end
if not _bL then
_bL=_dt
else
local _hq=_a.Smoothing*_ki
local _hr=1
if _hq>0.0001 then
_hr=1-math.exp(-dt/_hq)
end
_bL=_bL:Lerp(_dt,_hr)
end
else
_bL=nil
end
end))
local function _kE(_kF)
return math.random()*100<=_kF
end
local function _kG(_kH,_eV,_du)
if typeof(_du)~="Instance"or not _du.Parent then
return _eV
end
local _eW=_eV.Magnitude
if _eW==0 then _eW=1000 end
local _eX=_du.Size
local _eY=Vector3.new(
(math.random()-0.5)*(_eX.X+2)*0.2,
(math.random()-0.5)*(_eX.Y+2)*0.2,
(math.random()-0.5)*(_eX.Z+2)*0.2
)
if _eY.Magnitude==0 then
_eY=Vector3.new(0.1,0.1,0.1)
end
local _kI=_bL or _du.Position
local _hs=(_kI+_eY)-_kH
local _ht=_hs.Magnitude
if _ht==0 then
return _eV
end
return _hs.Unit*math.max(_eW,_ht)
end
local function _hu(_kJ,_kK)
if _o and _o.Parent then
return _kG(_kJ,_kK,_o)
end
return nil
end
local function _kL(_cM,_eZ)
if _cM=="FindPartOnRayWithIgnoreList"or _cM=="FindPartOnRayWithWhitelist"
or _cM=="FindPartOnRay"or _cM=="findPartOnRay"then
local _e0=_eZ[2]
if typeof(_e0)=="Ray"then
return _e0.Origin,_e0.Direction
end
elseif _cM=="Raycast"then
local o,d=_eZ[2],_eZ[3]
if typeof(o)=="Vector3"and typeof(d)=="Vector3"then
return o,d
end
end
return nil,nil
end
local function _kM(_bU,_dv,_dw,_hv)
local _hw=_b.Character
if not _hw then return false end
local _hx=workspace.CurrentCamera
local _kN=_hv and _hv.Magnitude or 0
if _dw and(_dw-_hx.CFrame.Position).Magnitude<=2 then
if _kN<30 then
return false
end
end
local _co=nil
if _dv=="Raycast"then
local _hy=_bU[4]
if typeof(_hy)=="RaycastParams"then
_co=_hy.FilterDescendantsInstances
end
elseif _dv=="FindPartOnRayWithIgnoreList"then
if typeof(_bU[3])=="table"then _co=_bU[3]end
elseif _dv=="FindPartOnRay"or _dv=="findPartOnRay"then
if typeof(_bU[3])=="table"then
_co=_bU[3]
elseif typeof(_bU[4])=="table"then
_co=_bU[4]
end
end
if _co then
for _,_kO in next,_co do
if _kO==_hw then
return true
end
end
end
if _dw and(_dw-_hx.CFrame.Position).Magnitude<=2 then
return true
end
return false
end
local _cp
local _hz=(newcclosure or function(f)return f end)(function(...)
local _dx=getnamecallmethod()
local self=...
if _eM or _bp.KilluaAimToken~=_cG or not _a.Aimbot
or self~=workspace or(checkcaller and checkcaller())then
return _cp(...)
end
if string.lower(_dx)~=string.lower(_a.Method)then
return _cp(...)
end
local _cq=table.pack(...)
local _dy,_e1=_kL(_dx,_cq)
if _dy and _e1 and _kM(_cq,_dx,_dy,_e1)
and _kE(_a.HitChance)then
local _e2=_hu(_dy,_e1)
if _e2 then
if _dx=="Raycast"then
_cq[3]=_e2
else
_cq[2]=Ray.new(_dy,_e2)
end
end
end
return _cp(table.unpack(_cq,1,_cq.n))
end)
local _hA=false
if getnamecallmethod then
pcall(function()
if hookmetamethod then
_cp=hookmetamethod(game,"__namecall",_hz)
elseif getrawmetatable and setreadonly then
local mt=getrawmetatable(game)
_cp=mt.__namecall
setreadonly(mt,false)
mt.__namecall=_hz
setreadonly(mt,true)
end
end)
_hA=_cp~=nil
end
if not _hA then
_g6("Este executor nao suporta o hook do Silent Aim. O Autoshoot ainda mira sozinho.")
end
local _dz=game:GetService("ReplicatedStorage")
local _dA=nil
local _cN=nil
task.spawn(function()
pcall(function()
local _hB=_dz:WaitForChild("GunRemotes",10)
_dA=_hB and _hB:WaitForChild("ShootEvent",10)
end)
pcall(function()
local _hC=_dz:WaitForChild("SharedModules",10)
local _hD=_hC and _hC:WaitForChild("GunTracers",10)
if _hD then
_cN=require(_hD)
end
end)
end)
local function _hE()
local _hF=_b.Character
if not _hF then return nil end
for _,_hG in ipairs(_hF:GetChildren())do
if _hG:IsA("Tool")then
return _hG
end
end
return nil
end
local _dB=RaycastParams.new()
_dB.FilterType=Enum.RaycastFilterType.Exclude
pcall(function()_dB.CollisionGroup="ClientBullet"end)
local _hH={}
local function _e3(_e4,_e5)
pcall(function()
local _kP=_b.PlayerGui.Home.hud.BottomRightFrame.GunFrame
local _e6=_kP:FindFirstChild("BulletsLabel")
if not _e6 then return end
if _e4:GetAttribute("Behavior")=="Sniper"then
local _kQ=_e4:GetAttribute("StoredAmmo")or 0
_e6.Text=_e5.." | ".._kQ
else
local _kR=_e4:GetAttribute("MaxAmmo")or _e5
_e6.Text=_e5.."/".._kR
end
end)
end
local function _kS(_hI,_e7,_kT,_kU)
local _e8=math.random()
local _hJ=_hI:GetAttribute("Behavior")
if _hJ=="Sniper"or _hJ=="Shotgun"then
_e8=math.sqrt(_e8)
end
local _kV=_hI:GetAttribute("Range")or 1000
local _kW=CFrame.new(_e7,_kT)
local _kX=360-720*math.random()
local _hK=(_kW*CFrame.Angles(0,0,math.rad(_kX))
*CFrame.Angles(0,_e8*_kU,0)).LookVector*_kV
local _dC=_eN(_e7,_hK,_dB)
local _kY=_dC and _dC.Instance or nil
local _kZ=_dC and _dC.Position or(_e7+_hK)
return _kY,_kZ
end
local function _k0(_1)
if not _1 or not _dA then return end
if not _o or not _o.Parent then return end
local _hL=_1:GetAttribute("Behavior")
local _k1=_1:GetAttribute("Local_ReloadSession")or 0
local _hM=_1:GetAttribute("Local_CurrentAmmo")or 0
if _k1~=0 then return end
if _hM<=0 then return end
local _e9=_b.Character
local _hN=_e9 and _e9:FindFirstChild("Head")
if not _hN then return end
local _cr=_hN.Position
_dB.FilterDescendantsInstances={_e9}
local _fa=_o.Position
local _hO=_hu(_cr,_fa-_cr)
if _hO then
_fa=_cr+_hO
end
local _k2=_1:GetAttribute("ProjectileCount")or 1
local _k3=_1:GetAttribute("SpreadRadius")or 0
local _hP=_1:FindFirstChild("Muzzle")
local _fb=_hP and _hP.Position or _cr
local _hQ={}
for _=1,_k2 do
local _k4,_dD=_kS(_1,_cr,_fa,_k3)
table.insert(_hQ,{_cr,_dD,_k4})
if _cN then
pcall(function()
if _hL=="Sniper"then
_cN.createSniper(_fb,_dD)
elseif _hL=="Taser"then
_cN.createTaser(_fb,_dD)
else
_cN.createBullet(_fb,_dD)
end
end)
end
end
pcall(function()_dA:FireServer(_hQ)end)
local _hR=_hM-1
_1:SetAttribute("Local_CurrentAmmo",_hR)
_e3(_1,_hR)
pcall(function()
local _dE=_1:FindFirstChild("Handle")
if not _dE then return end
local _hS=_dE:FindFirstChild("ShootSound")
if _hS then
local _fc=_hS:Clone()
_fc.Parent=_dE
_fc:Play()
game:GetService("Debris"):AddItem(_fc,5)
end
local _dF=_dE:FindFirstChild("Flare")
if _dF then
_dF.Enabled=true
task.delay(0.05,function()
if _dF then _dF.Enabled=false end
end)
end
end)
end
_e(_Z.Heartbeat:Connect(function()
if not _dA then return end
if not _a.Aimbot or not _a.Autoshoot then return end
if not _o or not _o.Parent then return end
local _hT=_b.Character
local _hU=_hT and _hT:FindFirstChildOfClass("Humanoid")
if not _hU or _hU.Health<=0 then return end
local _bV=_hE()
if not _bV then return end
local _dG=_bV:GetAttribute("FireRate")or 0.1
if not _bV:GetAttribute("AutoFire")then
_dG=_dG*1.5
end
if _bV.Name=="Remington 870"then
_dG=0.45
end
local _k5=_hH[_bV.Name]or 0
if(tick()-_k5)<_dG then return end
_hH[_bV.Name]=tick()
_k0(_bV)
end))
local _k6={"AK-47","Remington 870","M9","M700","M4A1","FAL","MP5","Revolver"}
local _fd=nil
task.spawn(function()
pcall(function()
local _hV=_dz:WaitForChild("GunRemotes",10)
_fd=_hV and _hV:WaitForChild("FuncReload",10)
end)
end)
local _fe={}
local function _k7(_l)
if not _l or not _fd then return end
if _fe[_l]then return end
local _k8=_l:GetAttribute("Local_ReloadSession")or 0
if _k8~=0 then return end
local _hW=_l:GetAttribute("Behavior")
local _hX=_l:GetAttribute("StoredAmmo")
if _hW=="Sniper"and _hX and _hX<=0 then
return
end
_fe[_l]=true
local _k9=_l:GetAttribute("ReloadTime")or 1
local _hY=tick()
_l:SetAttribute("Local_ReloadSession",_hY)
task.spawn(function()
pcall(function()_fd:InvokeServer()end)
end)
task.delay(_k9,function()
if _l:GetAttribute("Local_ReloadSession")==_hY then
if _hW=="Sniper"then
local _la=_l:GetAttribute("Local_CurrentAmmo")or 0
local _lb=_l:GetAttribute("MaxAmmo")or 1
if _la<_lb then
_l:SetAttribute("Local_CurrentAmmo",1)
_e3(_l,1)
end
else
local _hZ=_l:GetAttribute("MaxAmmo")or 0
_l:SetAttribute("Local_CurrentAmmo",_hZ)
_e3(_l,_hZ)
end
_l:SetAttribute("Local_ReloadSession",0)
end
_fe[_l]=nil
end)
end
_e(_Z.Heartbeat:Connect(function()
if not _a.AutoReload then return end
local _cO=_hE()
if not _cO then return end
if not table.find(_k6,_cO.Name)then return end
local _lc=_cO:GetAttribute("Local_CurrentAmmo")or 0
local _ld=_cO:GetAttribute("Local_ReloadSession")or 0
if _lc>0 or _ld~=0 then return end
_k7(_cO)
end))
local _dH=false
local _ff=Color3.fromRGB(255,255,0)
local _h0=function()end
task.spawn(function()
pcall(function()
local _h1=_dz:WaitForChild("SharedModules",10)
local _h2=_h1 and _h1:WaitForChild("GunTracers",10)
if not _h2 then return end
local _bv=require(_h2)
local _le=game:GetService("Debris")
local _lf=TweenInfo.new(0.8,Enum.EasingStyle.Quad,Enum.EasingDirection.In)
local _lg=TweenInfo.new(2.8,Enum.EasingStyle.Quad,Enum.EasingDirection.In)
local _h3=_bv.createTaser
local _h4=_bv.createSniper
local _h5=_bv.createBullet
local function _fg(p1,p2,_h6,_lh,_dI,_li)
local _lj=(p1-p2).Magnitude
local _x=Instance.new("Part")
_x.Name="RayPart"
_x.Material=Enum.Material.Neon
_x.Anchored=true
_x.Transparency=0.5
_x.Size=Vector3.new(_h6,_h6,_lj)
_x.CFrame=CFrame.new((p1+p2)/2,p2)
_x.CanCollide=false
_x.CanQuery=false
_x.CanTouch=false
_x.Color=_ff
_le:AddItem(_x,_lh)
if _li then
local _bW=Instance.new("SurfaceLight")
_bW.Color=_ff
_bW.Range=7
_bW.Face=Enum.NormalId.Bottom
_bW.Brightness=5
_bW.Angle=180
_bW.Parent=_x
if _dI then
_cF:Create(_bW,_dI,{Brightness=0}):Play()
end
end
if _dI then
_cF:Create(_x,_dI,{Transparency=1}):Play()
end
_x.Parent=workspace.CurrentCamera
end
_bv.createTaser=function(a,b,...)
if not _dH then return _h3(a,b,...)end
_fg(a,b,0.2,2,_lf,true)
end
_bv.createSniper=function(a,b,...)
if not _dH then return _h4(a,b,...)end
_fg(a,b,0.17,4,_lg,false)
end
_bv.createBullet=function(a,b,...)
if not _dH then return _h5(a,b,...)end
_fg(a,b,0.1,0.05,nil,false)
end
_h0=function()
_bv.createTaser=_h3
_bv.createSniper=_h4
_bv.createBullet=_h5
end
end)
end)
local _dJ={}
local _cs={}
local _fh=OverlapParams.new()
_fh.FilterType=Enum.RaycastFilterType.Exclude
local _fi=RaycastParams.new()
_fi.FilterType=Enum.RaycastFilterType.Exclude
local function _lk(p)
local cf,_fj=p.CFrame,p.Size
local r=(math.abs(cf.RightVector.Y)*_fj.X
+math.abs(cf.UpVector.Y)*_fj.Y
+math.abs(cf.LookVector.Y)*_fj.Z)/2
return cf.Position.Y-r,cf.Position.Y+r
end
local function _ll(_lm,_ln)
local _h7={_ln}
for _=1,5 do
_fi.FilterDescendantsInstances=_h7
local _h8=_eN(_lm,Vector3.new(0,-14,0),_fi)
if not _h8 then return nil end
local _dK=_h8.Instance
if _dK.CanCollide or _cs[_dK]then
return _dK
end
table.insert(_h7,_dK)
end
return nil
end
local _lo={
Vector3.new(0,0,0),
Vector3.new(1.8,0,0),Vector3.new(-1.8,0,0),
Vector3.new(0,0,1.8),Vector3.new(0,0,-1.8),
}
local function _lp()
local _ct=_b.Character
if not _ct then return end
local _h9=_ct:FindFirstChild("HumanoidRootPart")
local _dL=_ct:FindFirstChildOfClass("Humanoid")
for _,_cP in ipairs(_ct:GetDescendants())do
if _cP:IsA("BasePart")then
if _dJ[_cP]==nil then
_dJ[_cP]=_cP.CanCollide
end
_cP.CanCollide=false
end
end
if not _h9 then return end
local _cQ=_h9.Position
local _ia={}
local _dM={}
for _,_lq in ipairs(_lo)do
table.insert(_dM,_cQ+_lq)
end
if _dL and _dL.MoveDirection.Magnitude>0 then
table.insert(_dM,_cQ+_dL.MoveDirection*3)
table.insert(_dM,_cQ+_dL.MoveDirection*6)
end
for _,_lr in ipairs(_dM)do
local _cR=_ll(_lr,_ct)
if _cR then
_ia[_cR]=true
if _cs[_cR]then
_cs[_cR]=nil
pcall(function()_cR.CanCollide=true end)
end
end
end
_fh.FilterDescendantsInstances={_ct}
local ok,_ib=pcall(function()
return workspace:GetPartBoundsInRadius(_cQ,7,_fh)
end)
if not ok or not _ib then return end
local _ic=_cQ.Y
for _,p in ipairs(_ib)do
if p.CanCollide and not _ia[p]and not p:IsA("Terrain")then
local _id=p.Parent
local _ls=_id and _id:FindFirstChildOfClass("Humanoid")
if not _ls then
local _lt,_lu=_lk(p)
if _lu>_ic-1.5 and _lt<_ic+3 then
_cs[p]=true
p.CanCollide=false
end
end
end
end
end
local function _ie()
for _fk,_lv in pairs(_dJ)do
if _fk and _fk.Parent then
pcall(function()_fk.CanCollide=_lv end)
end
end
_dJ={}
for _fl in pairs(_cs)do
if _fl and _fl.Parent then
pcall(function()_fl.CanCollide=true end)
end
end
_cs={}
end
_e(_Z.Stepped:Connect(function()
if _a.Noclip then _lp()end
end))
_e(_Z.Heartbeat:Connect(function()
if not _a.Noclip then return end
local _if=_b.Character
if not _if then return end
for _,_fm in ipairs(_if:GetDescendants())do
if _fm:IsA("BasePart")and _fm.CanCollide then
_fm.CanCollide=false
end
end
end))
_e(_F.JumpRequest:Connect(function()
if not _a.InfJump then return end
local _ig=_b.Character
local _fn=_ig and _ig:FindFirstChildOfClass("Humanoid")
if _fn and _fn.Health>0 then
_fn:ChangeState(Enum.HumanoidStateType.Jumping)
end
end))
local _dN=0
local _dO=0
local function _ih()
local _dP={}
local _ii=_b:FindFirstChildOfClass("Backpack")
if _ii then
for _,t in ipairs(_ii:GetChildren())do
if t:IsA("Tool")then table.insert(_dP,t)end
end
end
local _ij=_b.Character
if _ij then
for _,t in ipairs(_ij:GetChildren())do
if t:IsA("Tool")then table.insert(_dP,t)end
end
end
table.sort(_dP,function(a,b)return a.Name<b.Name end)
return _dP
end
_e(_Z.Heartbeat:Connect(function(dt)
if not _a.SwapWeapons then return end
_dN=_dN+dt
if _dN<_a.SwapDelay then return end
_dN=0
local _ik=_b.Character
local _fo=_ik and _ik:FindFirstChildOfClass("Humanoid")
if not _fo or _fo.Health<=0 then return end
local _cS=_ih()
if next(_a.SwapSelected)~=nil then
local _il={}
for _,t in ipairs(_cS)do
if _a.SwapSelected[t.Name]then table.insert(_il,t)end
end
_cS=_il
end
if#_cS==0 then return end
_dO=(_dO%#_cS)+1
pcall(function()_fo:EquipTool(_cS[_dO])end)
end))
local _im=16
local function _bX()
local _in=_b.Character
return _in and _in:FindFirstChildOfClass("Humanoid")
end
local function _io()
local _ip=_bX()
if _ip then _ip.WalkSpeed=_im end
end
_e(_Z.Heartbeat:Connect(function()
if not _a.Speed then return end
local _dQ=_bX()
if _dQ and _dQ.Health>0 and _dQ.WalkSpeed~=_a.SpeedValue then
_dQ.WalkSpeed=_a.SpeedValue
end
end))
local _2,_bb=nil,nil
local function _fp()
if _2 then _2:Destroy()_2=nil end
if _bb then _bb:Destroy()_bb=nil end
local _iq=_bX()
if _iq then _iq.PlatformStand=false end
end
local function _ir()
_fp()
local _is=_b.Character
local _dR=_is and _is:FindFirstChild("HumanoidRootPart")
local _it=_bX()
if not _dR or not _it then return end
_2=Instance.new("BodyVelocity")
_2.MaxForce=Vector3.new(9e9,9e9,9e9)
_2.Velocity=Vector3.zero
_2.Parent=_dR
_bb=Instance.new("BodyGyro")
_bb.MaxTorque=Vector3.new(9e9,9e9,9e9)
_bb.P=9e4
_bb.CFrame=_dR.CFrame
_bb.Parent=_dR
_it.PlatformStand=true
end
_e(_Z.Heartbeat:Connect(function()
if not _a.Fly then return end
local _iu=_b.Character
local _dS=_iu and _iu:FindFirstChild("HumanoidRootPart")
local _fq=_bX()
if not _dS or not _fq or _fq.Health<=0 then return end
if not _2 or not _bb or _2.Parent~=_dS then
_ir()
if not _2 then return end
end
local _lw=workspace.CurrentCamera
local _fr=_lw.CFrame.LookVector
local _dT=Vector3.new(_fr.X,0,_fr.Z)
local md=_fq.MoveDirection
local _bw=Vector3.zero
if md.Magnitude>0 and _dT.Magnitude>0.001 then
local _iv=_dT.Unit
local _iw=md:Dot(_iv)
_bw=_fr*_iw+(md-_iv*_iw)
end
if _F:IsKeyDown(Enum.KeyCode.Space)then
_bw=_bw+Vector3.new(0,1,0)
end
if _F:IsKeyDown(Enum.KeyCode.LeftShift)or _F:IsKeyDown(Enum.KeyCode.Q)then
_bw=_bw-Vector3.new(0,1,0)
end
if _bw.Magnitude>1 then _bw=_bw.Unit end
_2.Velocity=_bw*_a.FlySpeed
if _dT.Magnitude>0.001 then
_bb.CFrame=CFrame.lookAt(_dS.Position,_dS.Position+_dT)
end
end))
local BG=Color3.fromRGB(247,245,253)
local _lx=Color3.fromRGB(255,255,255)
local _m=Color3.fromRGB(160,60,255)
local _cT=Color3.fromRGB(200,195,225)
local _ix=Color3.fromRGB(228,223,245)
local _fs=Color3.fromRGB(38,30,66)
local _bY=Color3.fromRGB(132,124,165)
local _ft=Color3.fromRGB(125,20,235)
local _iy=Color3.fromRGB(240,226,255)
local _ly,_lz,_bc,_dU=470,300,42,134
local _g=Instance.new("Frame")
_g.Name="Main"
_g.Size=UDim2.fromOffset(_ly,_lz)
_g.Position=UDim2.fromOffset(40,40)
_g.BackgroundColor3=Color3.new(1,1,1)
_g.BackgroundTransparency=0.12
_g.BorderSizePixel=0
_g.Active=true
_g.Parent=_q
Instance.new("UICorner",_g).CornerRadius=UDim.new(0,14)
local _dV=Instance.new("UIStroke")
_dV.Color=_m
_dV.Thickness=2
_dV.Transparency=0.15
_dV.Parent=_g
local _fu=Instance.new("UIGradient")
_fu.Rotation=90
_fu.Color=ColorSequence.new(BG,Color3.fromRGB(236,226,255))
_fu.Parent=_g
local _fv=Instance.new("UIScale")
_fv.Parent=_g
local _y=Instance.new("Frame")
_y.Name="TopBar"
_y.Size=UDim2.new(1,0,0,_bc)
_y.BackgroundColor3=Color3.new(1,1,1)
_y.BackgroundTransparency=0.04
_y.BorderSizePixel=0
_y.Active=true
_y.Parent=_g
Instance.new("UICorner",_y).CornerRadius=UDim.new(0,14)
local _fw=Instance.new("UIGradient")
_fw.Color=ColorSequence.new(Color3.fromRGB(196,84,255),Color3.fromRGB(122,36,255))
_fw.Parent=_y
local _bZ=Instance.new("Frame")
_bZ.Size=UDim2.new(1,0,0.5,0)
_bZ.Position=UDim2.fromScale(0,0.5)
_bZ.BackgroundColor3=Color3.new(1,1,1)
_bZ.BackgroundTransparency=0.04
_bZ.BorderSizePixel=0
_bZ.Parent=_y
local _iz=Instance.new("UIGradient")
_iz.Color=_fw.Color
_iz.Parent=_bZ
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
_cV.BackgroundColor3=_ix
_cV.BorderSizePixel=0
_cV.Parent=_g
local _cW=Instance.new("Frame")
_cW.Size=UDim2.new(0,1,1,-(_bc+1))
_cW.Position=UDim2.fromOffset(_dU,_bc+1)
_cW.BackgroundColor3=_ix
_cW.BorderSizePixel=0
_cW.Parent=_g
local _A=Instance.new("ScrollingFrame")
_A.Name="Sidebar"
_A.Size=UDim2.new(0,_dU,1,-(_bc+1))
_A.Position=UDim2.fromOffset(0,_bc+1)
_A.BackgroundTransparency=1
_A.BorderSizePixel=0
_A.ScrollBarThickness=2
_A.ScrollBarImageColor3=_m
_A.ScrollingDirection=Enum.ScrollingDirection.Y
_A.CanvasSize=UDim2.new()
_A.AutomaticCanvasSize=Enum.AutomaticSize.Y
_A.Parent=_g
local _dW=Instance.new("UIPadding")
_dW.PaddingTop=UDim.new(0,8)
_dW.PaddingLeft=UDim.new(0,8)
_dW.PaddingRight=UDim.new(0,8)
_dW.Parent=_A
local _fx=Instance.new("UIListLayout")
_fx.Padding=UDim.new(0,4)
_fx.SortOrder=Enum.SortOrder.LayoutOrder
_fx.Parent=_A
local _fy={}
local _fz={}
local _r={}
local _iA=true
local _iB,_iC={},{}
local _fA=0
local function _cX()
_fA=_fA+1
return _fA
end
local function _iD(_iE)
for n,_lA in pairs(_iB)do
_lA.Visible=(n==_iE)
end
for n,t in pairs(_iC)do
local _cY=(n==_iE)
t.button.BackgroundTransparency=_cY and 0.1 or 1
t.label.TextColor3=_cY and _ft or _bY
t.label.Font=_cY and Enum.Font.GothamBold or Enum.Font.GothamMedium
t.dot.BackgroundColor3=_cY and _m or _cT
t.bar.Visible=_cY
end
end
local function _bM(_b0)
local _B=Instance.new("TextButton")
_B.Name=_b0
_B.Size=UDim2.new(1,0,0,40)
_B.BackgroundColor3=_iy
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
_p:SetAttribute("Config",_iA)
_p.Size=UDim2.new(1,-(_dU+1),1,-(_bc+1))
_p.Position=UDim2.fromOffset(_dU+1,_bc+1)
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
local _fB=Instance.new("UIListLayout")
_fB.Padding=UDim.new(0,8)
_fB.SortOrder=Enum.SortOrder.LayoutOrder
_fB.Parent=_p
_B.MouseButton1Click:Connect(function()_iD(_b0)end)
_iB[_b0]=_p
_iC[_b0]={button=_B,label=_O,dot=_b1,bar=_bN}
return _p
end
local function _s(_lB,_lC)
local _be=Instance.new("Frame")
_be.Size=UDim2.new(1,0,0,_lC or 40)
_be.BackgroundColor3=_lx
_be.BackgroundTransparency=0.2
_be.BorderSizePixel=0
_be.LayoutOrder=_cX()
_be.Parent=_lB
Instance.new("UICorner",_be).CornerRadius=UDim.new(0,10)
local _dX=Instance.new("UIStroke")
_dX.Color=_m
_dX.Transparency=0.82
_dX.Thickness=1
_dX.Parent=_be
local _bx=Instance.new("TextLabel")
_bx.Size=UDim2.new(1,-70,1,0)
_bx.Position=UDim2.fromOffset(12,0)
_bx.BackgroundTransparency=1
_bx.Font=Enum.Font.GothamMedium
_bx.TextSize=14
_bx.TextXAlignment=Enum.TextXAlignment.Left
_bx.TextColor3=_fs
_bx.Parent=_be
return _be,_bx
end
local function _d(_iF,_iG,_iH,_lD)
local _iI,_lE=_s(_iF)
_lE.Text=_iG
local _P=Instance.new("TextButton")
_P.Size=UDim2.fromOffset(44,22)
_P.Position=UDim2.new(1,-56,0.5,-11)
_P.BackgroundColor3=_cT
_P.Text=""
_P.AutoButtonColor=false
_P.Parent=_iI
Instance.new("UICorner",_P).CornerRadius=UDim.new(1,0)
local _by=Instance.new("Frame")
_by.Size=UDim2.fromOffset(18,18)
_by.Position=UDim2.fromOffset(2,2)
_by.BackgroundColor3=Color3.new(1,1,1)
_by.BorderSizePixel=0
_by.Parent=_P
Instance.new("UICorner",_by).CornerRadius=UDim.new(1,0)
local on=_lD==true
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
_iH(on)
end)
if _iF:GetAttribute("Config")then
_fy[_iG]={
get=function()return on end,
set=function(v)
on=(v==true)
_P.BackgroundColor3=on and _m or _cT
_by.Position=on and UDim2.fromOffset(24,2)or UDim2.fromOffset(2,2)
_iH(on)
end,
}
end
return _iI
end
local function _b2(_lF,_lG,_lH,_dY,_lI,_lJ)
local _fC,_iJ=_s(_lF)
_iJ.Size=UDim2.new(0,_lH,1,0)
_iJ.Text=_lG
local function _iK(_lK,_lL)
local b=Instance.new("TextButton")
b.Size=UDim2.fromOffset(30,24)
b.Position=UDim2.new(1,_lL,0.5,-12)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=16
b.TextColor3=Color3.new(1,1,1)
b.Text=_lK
b.AutoButtonColor=true
b.Parent=_fC
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
return b
end
local _lM=_iK("-",-112)
local _lN=_iK("+",-42)
local _4=Instance.new("TextLabel")
_4.Size=UDim2.fromOffset(34,24)
_4.Position=UDim2.new(1,-80,0.5,-12)
_4.BackgroundTransparency=1
_4.Font=Enum.Font.GothamBold
_4.TextSize=13
_4.TextColor3=_fs
_4.Text=_dY()
_4.Parent=_fC
_lM.MouseButton1Click:Connect(function()
_lI()
_4.Text=_dY()
end)
_lN.MouseButton1Click:Connect(function()
_lJ()
_4.Text=_dY()
end)
table.insert(_fz,function()_4.Text=_dY()end)
return _fC
end
local _dZ={}
local function _b3(_lO,fn)
local ok,_lP=pcall(fn)
if not ok then
table.insert(_dZ,_lO..": "..tostring(_lP))
end
end
_b3("Main/Aimbot",function()
local _iL=_bM("Main")
local _f=_bM("Aimbot")
local function _fD(_lQ,_lR,_d0,_fE,_lS)
local _iM,_iN=_s(_lQ)
_iN.Size=UDim2.new(0,100,1,0)
_iN.Text=_lR
local _H=Instance.new("TextButton")
_H.Size=UDim2.fromOffset(124,24)
_H.Position=UDim2.new(1,-136,0.5,-12)
_H.BackgroundColor3=_m
_H.Font=Enum.Font.GothamBold
_H.TextSize=12
_H.TextColor3=Color3.new(1,1,1)
_H.AutoButtonColor=true
_H.Parent=_iM
Instance.new("UICorner",_H).CornerRadius=UDim.new(0,6)
local function _iO(_iP)
for _,o in ipairs(_d0)do
if o[2]==_iP then return o[1]end
end
return tostring(_iP)
end
_H.Text=_iO(_fE())
_H.MouseButton1Click:Connect(function()
local _iQ=1
for i,o in ipairs(_d0)do
if o[2]==_fE()then
_iQ=i
break
end
end
local _iR=_d0[(_iQ%#_d0)+1]
_lS(_iR[2])
_H.Text=_iR[1]
end)
table.insert(_fz,function()_H.Text=_iO(_fE())end)
return _iM
end
local function _lT(_bO)
_bO=string.lower((_bO or""):gsub("^%s+",""):gsub("%s+$",""))
if _bO==""then return nil end
local _fF
for _,p in ipairs(_Y:GetPlayers())do
local n,d=string.lower(p.Name),string.lower(p.DisplayName)
if n==_bO or d==_bO then return p.Name end
if not _fF and(n:find(_bO,1,true)or d:find(_bO,1,true))then
_fF=p.Name
end
end
return _fF or _bO
end
local function _iS(_iT,_lU,_c0)
local _iU,_lV=_s(_iT)
_lV:Destroy()
local _n=Instance.new("TextBox")
_n.Size=UDim2.new(1,-136,0,26)
_n.Position=UDim2.fromOffset(8,7)
_n.BackgroundColor3=_iy
_n.Font=Enum.Font.GothamMedium
_n.TextSize=12
_n.TextColor3=_fs
_n.PlaceholderText=_lU
_n.PlaceholderColor3=_bY
_n.Text=""
_n.ClearTextOnFocus=false
_n.TextXAlignment=Enum.TextXAlignment.Left
_n.Parent=_iU
Instance.new("UICorner",_n).CornerRadius=UDim.new(0,6)
local _iV=Instance.new("UIPadding")
_iV.PaddingLeft=UDim.new(0,6)
_iV.Parent=_n
local function _iW(_lW,_lX,_lY)
local b=Instance.new("TextButton")
b.Size=UDim2.fromOffset(_lY,24)
b.Position=UDim2.new(1,_lX,0.5,-12)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=12
b.TextColor3=Color3.new(1,1,1)
b.Text=_lW
b.AutoButtonColor=true
b.Parent=_iU
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
return b
end
local _lZ=_iW("Add",-120,44)
local _l0=_iW("Limpar",-68,52)
local _bz=Instance.new("Frame")
_bz.Size=UDim2.new(1,0,0,0)
_bz.AutomaticSize=Enum.AutomaticSize.Y
_bz.BackgroundTransparency=1
_bz.BorderSizePixel=0
_bz.LayoutOrder=_cX()
_bz.Parent=_iT
local _fG=Instance.new("UIListLayout")
_fG.Padding=UDim.new(0,6)
_fG.SortOrder=Enum.SortOrder.LayoutOrder
_fG.Parent=_bz
local function _d1()
for _,c in ipairs(_bz:GetChildren())do
if c:IsA("GuiObject")then c:Destroy()end
end
for i,_l1 in ipairs(_c0)do
local r,l=_s(_bz,30)
l.Text=_l1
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
_d1()
end)
end
end
local function _iX()
local _fH=_lT(_n.Text)
if not _fH then return end
for _,_l2 in ipairs(_c0)do
if string.lower(_l2)==string.lower(_fH)then
_n.Text=""
return
end
end
table.insert(_c0,_fH)
_n.Text=""
_d1()
end
_lZ.MouseButton1Click:Connect(_iX)
_n.FocusLost:Connect(function(_l3)
if _l3 then _iX()end
end)
_l0.MouseButton1Click:Connect(function()
table.clear(_c0)
_d1()
end)
_d1()
end
_d(_f,"Aimbot (Silent)",function(v)
_a.Aimbot=v
if not v then
_o=nil
_bL=nil
end
end)
_d(_f,"Autoshoot",function(v)
_a.Autoshoot=v
end)
_d(_f,"Auto Reload",function(v)
_a.AutoReload=v
end)
_fD(_f,"Metodo",{
{"Raycast","Raycast"},
{"FindPartOnRay","FindPartOnRay"},
{"RayIgnoreList","FindPartOnRayWithIgnoreList"},
{"RayWhitelist","FindPartOnRayWithWhitelist"},
},function()return _a.Method end,function(v)_a.Method=v end)
_fD(_f,"Parte alvo",{
{"Head","Head"},
{"HumanoidRootPart","HumanoidRootPart"},
{"Torso","Torso"},
{"Random","Random"},
},function()return _a.TargetPart end,function(v)_a.TargetPart=v end)
_fD(_f,"Modo de mira",{
{"FOV","FOV"},
{"Distancia","Distance"},
},function()return _a.AimMode end,function(v)_a.AimMode=v end)
_b2(_f,"Hit chance",100,
function()return _a.HitChance.."%"end,
function()_a.HitChance=math.clamp(_a.HitChance-5,0,100)end,
function()_a.HitChance=math.clamp(_a.HitChance+5,0,100)end)
local function _iY(_l4)
_a.Smoothing=math.clamp(math.floor((_a.Smoothing+_l4)*10+0.5)/10,0,1)
end
_b2(_f,"Smoothing",100,
function()return string.format("%.1f",_a.Smoothing)end,
function()_iY(-0.1)end,
function()_iY(0.1)end)
_b2(_f,"Distancia max.",110,
function()return tostring(_a.AimDist)end,
function()_a.AimDist=math.clamp(_a.AimDist-_a.AimDistStep,_a.AimDistMin,_a.AimDistMax)end,
function()_a.AimDist=math.clamp(_a.AimDist+_a.AimDistStep,_a.AimDistMin,_a.AimDistMax)end)
_d(_f,"Mostrar FOV",function(v)
_a.FOVEnabled=v
end,true)
_b2(_f,"Raio do FOV",100,
function()return tostring(_a.FOV)end,
function()_a.FOV=math.clamp(_a.FOV-_a.Step,_a.MinFOV,_a.MaxFOV);_eA()end,
function()_a.FOV=math.clamp(_a.FOV+_a.Step,_a.MinFOV,_a.MaxFOV);_eA()end)
_b2(_f,"Espessura FOV",110,
function()return tostring(_a.FOVThickness)end,
function()_a.FOVThickness=math.clamp(_a.FOVThickness-1,1,6);_bS.Thickness=_a.FOVThickness end,
function()_a.FOVThickness=math.clamp(_a.FOVThickness+1,1,6);_bS.Thickness=_a.FOVThickness end)
local _l5,_iZ=_s(_f)
_iZ.Size=UDim2.new(0,70,1,0)
_iZ.Text="Cor FOV"
local _i0={
{name="Verde",color=Color3.fromRGB(0,255,80)},
{name="Azul escuro",color=Color3.fromRGB(0,40,160)},
{name="Vermelho",color=Color3.fromRGB(255,30,30)},
{name="Preto",color=Color3.fromRGB(0,0,0)},
}
local _i1={}
local function _fI(_fJ)
_a.FOVColorIndex=_fJ
_bS.Color=_i0[_fJ].color
for i,b in ipairs(_i1)do
local st=b:FindFirstChildOfClass("UIStroke")
if i==_fJ then
st.Color=_ft
st.Thickness=2
else
st.Color=Color3.fromRGB(205,200,225)
st.Thickness=1
end
end
end
for i,c in ipairs(_i0)do
local b=Instance.new("TextButton")
b.Name=c.name
b.Size=UDim2.fromOffset(28,24)
b.Position=UDim2.new(1,-140+(i-1)*34,0.5,-12)
b.BackgroundColor3=c.color
b.Text=""
b.AutoButtonColor=false
b.Parent=_l5
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
Instance.new("UIStroke",b)
_i1[i]=b
b.MouseButton1Click:Connect(function()_fI(i)end)
end
_fI(1)
_r.selectFOVColor=_fI
_d(_f,"Team Check",function(v)_a.TeamCheck=v end,true)
_d(_f,"Wall Check",function(v)_a.WallCheck=v end,true)
_d(_f,"Ignorar amigos",function(v)_a.FriendCheck=v end,true)
_d(_f,"Ignorar ForceField",function(v)_a.ForceFieldCheck=v end,true)
_d(_f,"Ignorar caidos",function(v)_a.IgnoreDowned=v end,true)
_d(_f,"Prever movimento",function(v)_a.Predict=v end,true)
_d(_f,"Hostile Check",function(v)_a.HostileCheck=v end,false)
_d(_f,"Trespass Check",function(v)_a.TrespassCheck=v end,false)
_d(_f,"Mirar Inmates",function(v)_a.TargetTeams.Inmates=v end,_a.TargetTeams.Inmates)
_d(_f,"Mirar Guards",function(v)_a.TargetTeams.Guards=v end,_a.TargetTeams.Guards)
_d(_f,"Mirar Criminals",function(v)_a.TargetTeams.Criminals=v end,_a.TargetTeams.Criminals)
_iS(_f,"Mirar so em (nome)",_a.TargetOnPlayer)
_iS(_f,"Ignorar jogador (nome)",_a.IgnoreTargets)
local _Q
local _c1
local _l6=_d(_iL,"Trocar armas",function(v)
_a.SwapWeapons=v
if not v then _dO=0 end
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
_5.Parent=_l6
Instance.new("UICorner",_5).CornerRadius=UDim.new(0,6)
local _I=Instance.new("Frame")
_I.Name="SwapGroup"
_I.Size=UDim2.new(1,0,0,0)
_I.AutomaticSize=Enum.AutomaticSize.Y
_I.BackgroundTransparency=1
_I.BorderSizePixel=0
_I.LayoutOrder=_cX()
_I.Parent=_iL
local _fK=Instance.new("UIListLayout")
_fK.Padding=UDim.new(0,8)
_fK.SortOrder=Enum.SortOrder.LayoutOrder
_fK.Parent=_I
local _l7,_i2=_s(_I)
_i2.Size=UDim2.new(0,110,1,0)
_i2.Text="Escolher armas"
local _bf=Instance.new("TextButton")
_bf.Size=UDim2.fromOffset(70,24)
_bf.Position=UDim2.new(1,-80,0.5,-12)
_bf.BackgroundColor3=_m
_bf.Font=Enum.Font.GothamBold
_bf.TextSize=12
_bf.TextColor3=Color3.new(1,1,1)
_bf.Text="Atualizar"
_bf.Parent=_l7
Instance.new("UICorner",_bf).CornerRadius=UDim.new(0,6)
_Q=Instance.new("Frame")
_Q.Name="WeaponList"
_Q.Size=UDim2.new(1,0,0,0)
_Q.AutomaticSize=Enum.AutomaticSize.Y
_Q.BackgroundTransparency=1
_Q.BorderSizePixel=0
_Q.LayoutOrder=_cX()
_Q.Parent=_I
local _fL=Instance.new("UIListLayout")
_fL.Padding=UDim.new(0,8)
_fL.SortOrder=Enum.SortOrder.LayoutOrder
_fL.Parent=_Q
_c1=function()
for _,_i3 in ipairs(_Q:GetChildren())do
if _i3:IsA("GuiObject")then _i3:Destroy()end
end
local _fM,_fN={},{}
for _,t in ipairs(_ih())do
if not _fM[t.Name]then
_fM[t.Name]=true
table.insert(_fN,t.Name)
end
end
for _i4 in pairs(_a.SwapSelected)do
if not _fM[_i4]then _a.SwapSelected[_i4]=nil end
end
if#_fN==0 then
local _m4,_fO=_s(_Q)
_fO.Size=UDim2.new(1,-24,1,0)
_fO.TextColor3=_bY
_fO.Text="Nenhuma arma encontrada"
return
end
for _,_fP in ipairs(_fN)do
_d(_Q,_fP,function(on)
_a.SwapSelected[_fP]=on or nil
end,_a.SwapSelected[_fP]==true)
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
local _d2=_bM("ESP")
_d(_d2,"ESP",function(v)
_a.ESP=v
if v then
_gV()
_do()
else
_gX()
end
end)
_d(_d2,"Linha ESP",function(v)_a.ESPLine=v;_do()end)
_d(_d2,"Caixa ESP",function(v)_a.ESPBox=v;_do()end)
_d(_d2,"Nick",function(v)_a.ESPName=v;_do()end)
end)
_b3("Player",function()
local _d3=_bM("Player")
_d(_d3,"Speed",function(v)
_a.Speed=v
if v then
local _fQ=_bX()
if _fQ and _fQ.WalkSpeed~=_a.SpeedValue then
_im=_fQ.WalkSpeed
end
else
_io()
end
end)
_b2(_d3,"Velocidade",90,
function()return tostring(_a.SpeedValue)end,
function()_a.SpeedValue=math.clamp(_a.SpeedValue-_a.SpeedStep,_a.MinSpeed,_a.MaxSpeed)end,
function()_a.SpeedValue=math.clamp(_a.SpeedValue+_a.SpeedStep,_a.MinSpeed,_a.MaxSpeed)end)
_d(_d3,"Noclip",function(v)
_a.Noclip=v
if not v then _ie()end
end)
_d(_d3,"Pulo infinito",function(v)
_a.InfJump=v
end)
end)
_iA=false
_b3("Conf",function()
do
local _i5=game:GetService("HttpService")
local _c2="KilluaHub_config.json"
local _fR="KilluaHub_autoload.txt"
local _fS=_bM("Conf")
local _i6={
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
local _m5,_b4=_s(_fS,40)
_b4.Size=UDim2.new(1,-24,1,0)
_b4.TextSize=12
_b4.TextWrapped=true
_b4.TextColor3=_bY
_b4.Text="Salva as opcoes ativas do hub neste aparelho."
local function _J(_l8,_l9)
_b4.Text=_l8
_b4.TextColor3=_l9 and Color3.fromRGB(0,150,60)or Color3.fromRGB(220,50,50)
end
local function _ma()
local _d4={version=1,switches={},values={}}
for _mb,_mc in pairs(_fy)do
_d4.switches[_mb]=_mc.get()
end
for _,_i7 in ipairs(_i6)do
_d4.values[_i7.name]=_a[_i7.name]
end
_d4.values.FOVColorIndex=_a.FOVColorIndex
return _d4
end
local function _md(_d5)
local _fT=type(_d5.values)=="table"and _d5.values or{}
local _me=type(_d5.switches)=="table"and _d5.switches or{}
for _,_b5 in ipairs(_i6)do
local v=_fT[_b5.name]
if _b5.allowed then
if type(v)=="string"and _b5.allowed[v]then _a[_b5.name]=v end
elseif type(v)=="number"then
_a[_b5.name]=math.clamp(v,_b5.min,_b5.max)
end
end
_eA()
_bS.Thickness=_a.FOVThickness
if type(_fT.FOVColorIndex)=="number"and _r.selectFOVColor then
local _fU=math.floor(_fT.FOVColorIndex)
if _fU>=1 and _fU<=4 then pcall(_r.selectFOVColor,_fU)end
end
for _,_mf in ipairs(_fz)do
pcall(_mf)
end
for _mg,_mh in pairs(_fy)do
local v=_me[_mg]
if type(v)=="boolean"then
pcall(_mh.set,v)
end
end
end
local function _mi()
if not writefile then
_J("Seu executor nao consegue salvar arquivos",false)
return
end
local ok=pcall(function()
writefile(_c2,_i5:JSONEncode(_ma()))
end)
if ok then _J("Configuracoes salvas!",true)else _J("Falha ao salvar",false)end
end
local function _i8(_d6)
if not(readfile and isfile)then
if not _d6 then _J("Seu executor nao consegue ler arquivos",false)end
return
end
local _mj,_mk=pcall(isfile,_c2)
if not(_mj and _mk)then
if not _d6 then _J("Nenhuma configuracao salva ainda",false)end
return
end
local ok,_i9=pcall(function()
return _i5:JSONDecode(readfile(_c2))
end)
if not ok or type(_i9)~="table"then
if not _d6 then _J("Arquivo de configuracao invalido",false)end
return
end
_md(_i9)
if not _d6 then _J("Configuracoes carregadas!",true)end
end
local function _ml()
if not delfile then
_J("Seu executor nao consegue apagar arquivos",false)
return
end
local _mm,_mn=pcall(isfile or function()return false end,_c2)
if not(_mm and _mn)then
_J("Nenhuma configuracao salva",false)
return
end
local ok=pcall(delfile,_c2)
if ok then _J("Configuracao apagada",true)else _J("Falha ao apagar",false)end
end
local function _fV(_mo,_mp)
local _mq,_mr=_s(_fS,40)
_mr:Destroy()
local b=Instance.new("TextButton")
b.Size=UDim2.new(1,-16,0,28)
b.Position=UDim2.fromOffset(8,6)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=13
b.TextColor3=Color3.new(1,1,1)
b.Text=_mo
b.Parent=_mq
Instance.new("UICorner",b).CornerRadius=UDim.new(0,8)
b.MouseButton1Click:Connect(_mp)
end
_fV("Salvar configuracoes",_mi)
_fV("Carregar configuracoes",function()_i8(false)end)
local function _ja()
if not(isfile and readfile)then return false end
local ok,_ms=pcall(function()
return isfile(_fR)and readfile(_fR)or""
end)
return ok and _ms=="1"
end
_d(_fS,"Carregar ao iniciar",function(v)
if writefile then
pcall(writefile,_fR,v and"1"or"0")
end
if v then
_J("Vai carregar a configuracao salva ao abrir o hub",true)
else
_J("Carregamento automatico desligado",true)
end
end,_ja())
_fV("Apagar configuracao salva",_ml)
_r.load=_i8
_r.autoloadEnabled=_ja
end
end)
_b3("Creditos",function()
local _mt=_bM("Creditos")
do
local _m6,_jb=_s(_mt)
_jb.Size=UDim2.new(1,-24,1,0)
_jb.Text="feito por killua_ds22"
end
end)
_b3("ADMIN",function()
if _gl then
local _c3=_bM("ADMIN")
_d(_c3,"Fly",function(v)
_a.Fly=v
if v then _ir()else _fp()end
end)
_b2(_c3,"Velocidade fly",110,
function()return tostring(_a.FlySpeed)end,
function()_a.FlySpeed=math.clamp(_a.FlySpeed-_a.FlyStep,_a.FlyMin,_a.FlyMax)end,
function()_a.FlySpeed=math.clamp(_a.FlySpeed+_a.FlyStep,_a.FlyMin,_a.FlyMax)end)
_d(_c3,"Cor da bala",function(v)
_dH=v
end)
local _mu,_jc=_s(_c3)
_jc.Size=UDim2.new(0,44,1,0)
_jc.Text="Cor"
local _jd={
{name="Amarelo",color=Color3.fromRGB(255,255,0)},
{name="Vermelho",color=Color3.fromRGB(255,40,40)},
{name="Azul",color=Color3.fromRGB(40,120,255)},
{name="Verde",color=Color3.fromRGB(0,255,80)},
{name="Roxo",color=Color3.fromRGB(170,70,255)},
{name="Rosa",color=Color3.fromRGB(255,100,200)},
{name="Branco",color=Color3.fromRGB(255,255,255)},
}
local _je={}
local function _jf(_jg)
_ff=_jd[_jg].color
for i,b in ipairs(_je)do
local st=b:FindFirstChildOfClass("UIStroke")
if i==_jg then
st.Color=_ft
st.Thickness=2.5
else
st.Color=Color3.fromRGB(205,200,225)
st.Thickness=1
end
end
end
for i,c in ipairs(_jd)do
local b=Instance.new("TextButton")
b.Name=c.name
b.Size=UDim2.fromOffset(24,24)
b.Position=UDim2.new(1,-216+(i-1)*30,0.5,-12)
b.BackgroundColor3=c.color
b.Text=""
b.AutoButtonColor=false
b.Parent=_mu
Instance.new("UICorner",b).CornerRadius=UDim.new(0,6)
local st=Instance.new("UIStroke")
st.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
st.Parent=b
_je[i]=b
b.MouseButton1Click:Connect(function()_jf(i)end)
end
_jf(1)
local _m7,_c4=_s(_c3,62)
_c4.Size=UDim2.new(1,-24,1,0)
_c4.TextSize=12
_c4.TextWrapped=true
_c4.TextColor3=_bY
_c4.Text="Joystick/WASD anda na direcao da camera. PC: Space sobe, Shift/Q desce. Celular: olhe pra cima ou pra baixo."
end
end)
_b3("COISAX_DDONO",function()
if not _eh then return end
local _jh=_bM("COISAX_DDONO")
local _fW=Enum.Font.Code
local _bA=nil
local _bg=nil
local _c,_i,_t,_d7
local _bB,_b6,_b7
local _ji,_d8,_c5
local function _d9()
_bA=nil
local _jj=workspace.CurrentCamera
local _jk=_bX()
if _jj and _jk then _jj.CameraSubject=_jk end
end
local function _mv(_jl)
_bA=_jl
local _jm=workspace.CurrentCamera
local _jn=_jl.Character
local _jo=_jn and _jn:FindFirstChildOfClass("Humanoid")
if _jm and _jo then _jm.CameraSubject=_jo end
end
local function _ea()
if _b7 then
_b7.Text=(_bA~=nil and _bA==_bg)and"UNVIEW"or"VIEW"
end
end
local function _mw(_mx)
local _eb=_b.Character
local _my=_eb and _eb:FindFirstChild("HumanoidRootPart")
local _jp=_mx.Character
local _jq=_jp and _jp:FindFirstChild("HumanoidRootPart")
if _eb and _my and _jq then
_eb:PivotTo(_jq.CFrame*CFrame.new(0,0,3))
end
end
_e(_Z.Heartbeat:Connect(function()
if not _bA then return end
if not _bA.Parent then
_d9()
_ea()
return
end
local _jr=_bA.Character
local _fX=_jr and _jr:FindFirstChildOfClass("Humanoid")
local _fY=workspace.CurrentCamera
if _fX and _fY and _fY.CameraSubject~=_fX then
_fY.CameraSubject=_fX
end
end))
local function _c6(_mz,x,y,w,h,_mA,_mB,_mC)
local l=Instance.new("TextLabel")
l.Position=UDim2.fromOffset(x,y)
l.Size=UDim2.new(0,w,0,h)
l.BackgroundTransparency=1
l.Font=_fW
l.TextSize=_mA
l.TextColor3=_mB
l.TextXAlignment=Enum.TextXAlignment.Left
l.Text=_mC
l.Parent=_mz
return l
end
local function _fZ(_mD,_mE,_mF)
local b=Instance.new("TextButton")
b.BackgroundColor3=Color3.fromRGB(28,28,36)
b.AutoButtonColor=true
b.Font=_fW
b.TextSize=12
b.TextColor3=_mF
b.Text=_mE
b.Parent=_mD
Instance.new("UICorner",b).CornerRadius=UDim.new(0,4)
local st=Instance.new("UIStroke")
st.Color=Color3.fromRGB(55,55,68)
st.Thickness=1
st.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
st.Parent=b
return b
end
local _js=false
local function _mG()
if _js then return end
_js=true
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
local _f0=Instance.new("UIStroke")
_f0.Color=Color3.fromRGB(50,50,62)
_f0.Thickness=1.5
_f0.Parent=_c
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
_bh.Font=_fW
_bh.TextSize=14
_bh.TextColor3=Color3.fromRGB(235,235,240)
_bh.Text="X"
_bh.Parent=_b8
Instance.new("UICorner",_bh).CornerRadius=UDim.new(0,4)
_d7=_c6(_c,14,44,200,12,10,Color3.fromRGB(120,120,132),"PLAYERS / 0")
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
local _f1=Instance.new("UIListLayout")
_f1.Padding=UDim.new(0,4)
_f1.SortOrder=Enum.SortOrder.LayoutOrder
_f1.Parent=_i
_t=Instance.new("Frame")
_t.Position=UDim2.fromOffset(10,52)
_t.Size=UDim2.new(1,-20,1,-62)
_t.BackgroundColor3=Color3.fromRGB(18,18,24)
_t.BorderSizePixel=0
_t.Visible=false
_t.Parent=_c
Instance.new("UICorner",_t).CornerRadius=UDim.new(0,5)
local _f2=_fZ(_t,"< VOLTAR",Color3.fromRGB(180,180,195))
_f2.Position=UDim2.fromOffset(8,8)
_f2.Size=UDim2.fromOffset(82,24)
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
local _mH={
Color3.fromRGB(235,235,240),Color3.fromRGB(120,120,132),Color3.fromRGB(120,120,132),
Color3.fromRGB(120,120,132),Color3.fromRGB(120,120,132),
}
for i=1,5 do
local _mI=(i==1)and 14 or 11
_b6[i]=_c6(_t,94,44+(i-1)*17,190,16,_mI,_mH[i],"")
end
_b7=_fZ(_t,"VIEW",Color3.fromRGB(90,200,255))
_b7.AnchorPoint=Vector2.new(0,1)
_b7.Position=UDim2.new(0,10,1,-10)
_b7.Size=UDim2.new(0.5,-15,0,34)
local _ec=_fZ(_t,"TP",Color3.fromRGB(110,230,140))
_ec.AnchorPoint=Vector2.new(1,1)
_ec.Position=UDim2.new(1,-10,1,-10)
_ec.Size=UDim2.new(0.5,-15,0,34)
_b7.MouseButton1Click:Connect(function()
if not _bg then return end
if _bA==_bg then
_d9()
else
_mv(_bg)
end
_ea()
end)
_ec.MouseButton1Click:Connect(function()
if _bg then _mw(_bg)end
end)
local _f3,_jt,_c7=false,nil,nil
_b8.InputBegan:Connect(function(_f4)
if _f4.UserInputType==Enum.UserInputType.MouseButton1
or _f4.UserInputType==Enum.UserInputType.Touch then
_f3=true
_jt=_f4.Position
_c7=_c.Position
end
end)
_e(_F.InputChanged:Connect(function(_f5)
if _f3 and(_f5.UserInputType==Enum.UserInputType.MouseMovement
or _f5.UserInputType==Enum.UserInputType.Touch)then
local _ju=_f5.Position-_jt
_c.Position=UDim2.new(_c7.X.Scale,_c7.X.Offset+_ju.X,
_c7.Y.Scale,_c7.Y.Offset+_ju.Y)
end
end))
_e(_F.InputEnded:Connect(function(_jv)
if _jv.UserInputType==Enum.UserInputType.MouseButton1
or _jv.UserInputType==Enum.UserInputType.Touch then
_f3=false
end
end))
_bh.MouseButton1Click:Connect(function()
_c.Visible=false
if _r.ownerPanelClosed then _r.ownerPanelClosed()end
end)
_f2.MouseButton1Click:Connect(function()
_d8()
end)
end
_ji=function(_6)
_bg=_6
_i.Visible=false
_d7.Visible=false
_t.Visible=true
local _mJ=_6.DisplayName~=""and _6.DisplayName or _6.Name
_b6[1].Text=_mJ
_b6[2].Text="Username: @".._6.Name
_b6[3].Text="User ID: "..tostring(_6.UserId)
_b6[4].Text="AccAge: "..tostring(_6.AccountAge).." dias"
_b6[5].Text="Team: "..(_6.Team and _6.Team.Name or"-")
_bB.Image=""
task.spawn(function()
local ok,_mK=pcall(function()
return _Y:GetUserThumbnailAsync(_6.UserId,Enum.ThumbnailType.HeadShot,Enum.ThumbnailSize.Size100x100)
end)
if ok and _bg==_6 and _bB then
_bB.Image=_mK
end
end)
_ea()
end
_d8=function()
_bg=nil
_t.Visible=false
_i.Visible=true
_d7.Visible=true
_c5()
end
_c5=function()
if not _i then return end
for _,c in ipairs(_i:GetChildren())do
if c:IsA("GuiObject")then c:Destroy()end
end
local _f6=_Y:GetPlayers()
table.sort(_f6,function(a,b)
return string.lower(a.DisplayName)<string.lower(b.DisplayName)
end)
_d7.Text="PLAYERS / "..#_f6
for i,_cu in ipairs(_f6)do
local _7=Instance.new("TextButton")
_7.Size=UDim2.new(1,-6,0,54)
_7.BackgroundColor3=Color3.fromRGB(22,22,28)
_7.AutoButtonColor=false
_7.Text=""
_7.LayoutOrder=i
_7.Parent=_i
Instance.new("UICorner",_7).CornerRadius=UDim.new(0,4)
local _ed=Instance.new("Frame")
_ed.Size=UDim2.new(0,4,1,0)
_ed.BackgroundColor3=_cu.TeamColor.Color
_ed.BorderSizePixel=0
_ed.Parent=_7
local _mL=_cu.DisplayName~=""and _cu.DisplayName or _cu.Name
_c6(_7,14,8,220,18,14,Color3.fromRGB(235,235,240),_mL)
_c6(_7,14,29,220,14,11,Color3.fromRGB(110,110,124),"@".._cu.Name)
_7.MouseButton1Click:Connect(function()
_ji(_cu)
end)
end
end
_e(_Y.PlayerRemoving:Connect(function(_jw)
if _bA==_jw then
_d9()
_ea()
end
if _c and _c.Visible then
if _bg==_jw then
_d8()
elseif _i.Visible then
task.defer(_c5)
end
end
end))
_e(_Y.PlayerAdded:Connect(function()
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
local _m8,_ca=_s(_jh,46)
_ca.Size=UDim2.new(1,-24,1,0)
_ca.TextSize=12
_ca.TextWrapped=true
_ca.TextColor3=_bY
_ca.Text="Abra a PlayerList ou toque em Fugir da prisao."
local function _c9(_mM,_mN)
_ca.Text=_mM
_ca.TextColor3=_mN and Color3.fromRGB(0,150,60)or Color3.fromRGB(220,50,50)
end
local function _mO()
local _jx=game:GetService("Teams"):FindFirstChild("Criminals")
for _,_cb in ipairs(workspace:GetDescendants())do
if _cb:IsA("SpawnLocation")then
local _mP=string.lower(_cb.Name.." "..(_cb.Parent and _cb.Parent.Name or""))
local _mQ=string.find(_mP,"criminal",1,true)~=nil
local _mR=_jx~=nil and not _cb.Neutral and _cb.TeamColor==_jx.TeamColor
if _mQ or _mR then
return _cb.CFrame+Vector3.new(0,4,0)
end
end
end
return nil
end
local function _mS()
local _jy=_b.Character
if not _jy then
_c9("Personagem nao encontrado",false)
return false
end
if not _c8 then
_c8=_mO()
end
if not _c8 then
_c9("Ponto de fuga nao encontrado. Va para fora da prisao e toque em Salvar posicao de fuga.",false)
return false
end
_jy:PivotTo(_c8)
_c9("Teleportado para o ponto de fuga",true)
return true
end
local function _f7(_mT,_mU)
local _mV,_mW=_s(_jh,40)
_mW:Destroy()
local b=Instance.new("TextButton")
b.Size=UDim2.new(1,-16,0,28)
b.Position=UDim2.fromOffset(8,6)
b.BackgroundColor3=_m
b.Font=Enum.Font.GothamBold
b.TextSize=13
b.TextColor3=Color3.new(1,1,1)
b.Text=_mT
b.Parent=_mV
Instance.new("UICorner",b).CornerRadius=UDim.new(0,8)
b.MouseButton1Click:Connect(function()_mU(b)end)
return b
end
local _f8
_f8=_f7("Abrir PlayerList",function()
_mG()
_c.Visible=not _c.Visible
if _c.Visible then
_d8()
end
_f8.Text=_c.Visible and"Fechar PlayerList"or"Abrir PlayerList"
end)
_r.ownerPanelClosed=function()
_f8.Text="Abrir PlayerList"
end
_f7("Fugir da prisao",function()
_mS()
end)
_f7("Salvar posicao de fuga (onde voce esta)",function()
local _jz=_b.Character
local _jA=_jz and _jz:FindFirstChild("HumanoidRootPart")
if _jA then
_c8=_jA.CFrame
_c9("Posicao de fuga salva!",true)
else
_c9("Personagem nao encontrado",false)
end
end)
_r.ownerCleanup=function()
pcall(_d9)
if _c then pcall(function()_c:Destroy()end)end
end
end)
if#_dZ>0 then
local _jB=table.concat(_dZ,"\n")
_g6("Erro no menu: ".._dZ[1])
if setclipboard then pcall(setclipboard,_jB)end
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
_R.Text="Erro ao montar o menu (ja copiado):\n".._jB
_R.Parent=_g
end
_iD("Main")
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
local _f9=Instance.new("UIStroke")
_f9.Color=Color3.new(1,1,1)
_f9.Thickness=1.2
_f9.Parent=_j
local function _ga(_mX)
if _mX then
_g.Position=_j.Position
_fv.Scale=0.9
_g.Visible=true
_j.Visible=false
_cF:Create(
_fv,
TweenInfo.new(0.2,Enum.EasingStyle.Back,Enum.EasingDirection.Out),
{Scale=1}
):Play()
else
_j.Position=_g.Position
_g.Visible=false
_j.Visible=true
end
end
local function _mY()
_ga(not _g.Visible)
end
_3.MouseButton1Click:Connect(function()
_ga(false)
end)
do
local _ee,_ef,_jC,_da=false,false,nil,nil
_j.InputBegan:Connect(function(_gb)
if _gb.UserInputType==Enum.UserInputType.MouseButton1
or _gb.UserInputType==Enum.UserInputType.Touch then
_ee=true
_ef=false
_jC=_gb.Position
_da=_j.Position
end
end)
_e(_F.InputChanged:Connect(function(_gc)
if _ee and(_gc.UserInputType==Enum.UserInputType.MouseMovement
or _gc.UserInputType==Enum.UserInputType.Touch)then
local _gd=_gc.Position-_jC
if _gd.Magnitude>6 then _ef=true end
if _ef then
_j.Position=UDim2.new(
_da.X.Scale,_da.X.Offset+_gd.X,
_da.Y.Scale,_da.Y.Offset+_gd.Y
)
end
end
end))
_e(_F.InputEnded:Connect(function(_jD)
if _ee and(_jD.UserInputType==Enum.UserInputType.MouseButton1
or _jD.UserInputType==Enum.UserInputType.Touch)then
_ee=false
if not _ef then
_ga(true)
end
end
end))
end
do
local _ge,_jE,_db=false,nil,nil
_e(_y.InputBegan:Connect(function(_gf)
if _cU then return end
if _gf.UserInputType==Enum.UserInputType.MouseButton1
or _gf.UserInputType==Enum.UserInputType.Touch then
_ge=true
_jE=_gf.Position
_db=_g.Position
end
end))
_e(_F.InputChanged:Connect(function(_gg)
if _ge and(_gg.UserInputType==Enum.UserInputType.MouseMovement
or _gg.UserInputType==Enum.UserInputType.Touch)then
local _jF=_gg.Position-_jE
_g.Position=UDim2.new(
_db.X.Scale,_db.X.Offset+_jF.X,
_db.Y.Scale,_db.Y.Offset+_jF.Y
)
end
end))
_e(_F.InputEnded:Connect(function(_jG)
if _jG.UserInputType==Enum.UserInputType.MouseButton1
or _jG.UserInputType==Enum.UserInputType.Touch then
_ge=false
end
end))
end
_e(_F.InputBegan:Connect(function(_mZ,_m0)
if _m0 then return end
if _mZ.KeyCode==Enum.KeyCode.RightShift then
_mY()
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
pcall(_fp)
pcall(_h0)
if _r.ownerCleanup then pcall(_r.ownerCleanup)end
pcall(_io)
pcall(_ie)
for _,c in ipairs(_ez)do
pcall(function()c:Disconnect()end)
end
_ez={}
_gX()
pcall(function()_q:Destroy()end)
end
end,_gk)
if not _m1 then
_gh(_m2)
end
