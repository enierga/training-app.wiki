import React from 'react';
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <p>
          Question 1 Goes Here
        </p>
        <input defaultValue='Answer Goes Here' className="input">
        </input>
        <p>
          Question 2 Goes Here
        </p>
        <input defaultValue='Answer Goes Here' className="input">
        </input>
        
        
        
        <button onClick = {shoot} className="button">
          Submit
        </button>
      </header>
    </div>
  );
}
function shoot(){
  alert("Answer submitted");
}

export default App;