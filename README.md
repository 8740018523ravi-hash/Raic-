# Raic-
Website create 
.products{
  padding: 30px 15px;
  text-align: center;
}

.products h3{
  margin-bottom: 15px;
  border-bottom: 2px solid #fff;
  display: inline-block;
}

.product-grid{
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 6px;
  margin-top: 15px;
}

.product{
  height: 110px;
  background:#111;
  border:1px solid #222;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:13px;
}

@media(max-width:768px){
  .product-grid{
    grid-template-columns: repeat(2,1fr);
  }
}
