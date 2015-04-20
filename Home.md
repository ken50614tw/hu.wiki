if myHero.charName ~= "Khazix" then return end
 
function OnWndMsg(Msg, Key)
if Msg == WM_LBUTTONUP then
local MouseMove = Vector(myHero) + (Vector(mousePos) - Vector(myHero)):normalized() * 20000
CastSpell(2, MouseMove.x, MouseMove.z)
end
end
 
function OnLoad()
print("Thanks to Ralphlol for rewriting this script")
end