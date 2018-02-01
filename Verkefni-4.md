function Geymflaug(name, life)
{
		this.name = name;
    this.life = life;
}

Geymflaug.prototype.ShowName = function()
{
		alert("Nafn geymflaugar er " + this.name);
};

geymflaug1 = new Geymflaug("SpaceRacer", 10);
geymflaug2 = new Geymflaug("SpaceRacer", 10);
geymflaug3 = new Geymflaug("LateRacer", 10);

geymflaug3.name

Geymflaug.prototype.fly = function(speed)
{
		this.speed = speed;
};