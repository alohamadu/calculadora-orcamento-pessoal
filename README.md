# 🌸 Diário de Gratidão

Uma aplicação web simples onde o usuário pode registrar 3 coisas pelas quais foi grato em cada dia.  
O objetivo do projeto é incentivar hábitos positivos e demonstrar conceitos fundamentais de front-end com React.  

---

## Tecnologias Utilizadas
- React  
- JavaScript (ES6+)  
- HTML5  
- CSS3  

---

## O que aprendi
- **Gerenciamento de Estado:** uso do `useState` para armazenar as entradas diárias de gratidão.  
- **Componentização:** criação de componentes como `Formulario`, `ListaDeGratidoes` e `CardGratidao`.  
- **Props:** passagem de informações entre os componentes (ex: formulário → lista).  
- **Renderização Condicional:** exibir mensagem especial quando não houver registros ainda.  

---

## Status do Projeto
✅ Protótipo funcional concluído.  
✨ Futuramente, pretendo adicionar exportação em PDF e design mais estilizado.  

---

## Código Base (React)

```jsx
import React, { useState } from "react";

function DiarioDeGratidao() {
  const [entrada, setEntrada] = useState("");
  const [registros, setRegistros] = useState([]);

  const adicionarRegistro = () => {
    if (entrada.trim() !== "") {
      setRegistros([...registros, entrada]);
      setEntrada("");
    }
  };

  return (
    <div style={{ fontFamily: "Arial", textAlign: "center", padding: "20px" }}>
      <h1>🌸 Diário de Gratidão 🌸</h1>
      <input
        type="text"
        placeholder="Escreva algo pelo qual é grato hoje..."
        value={entrada}
        onChange={(e) => setEntrada(e.target.value)}
        style={{ padding: "8px", width: "60%" }}
      />
      <button
        onClick={adicionarRegistro}
        style={{ marginLeft: "10px", padding: "8px 16px" }}
      >
        Adicionar
      </button>

      <h2>✨ Registros ✨</h2>
      {registros.length === 0 ? (
        <p>Nenhum registro ainda. Comece hoje mesmo!</p>
      ) : (
        <ul style={{ listStyle: "none", padding: 0 }}>
          {registros.map((item, index) => (
            <li
              key={index}
              style={{
                background: "#fce4ec",
                margin: "8px auto",
                padding: "10px",
                borderRadius: "8px",
                width: "60%",
              }}
            >
              {item}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default DiarioDeGratidao;

---

## 👩‍💻 Autora
**Maria Eduarda Borges**  
- [LinkedIn](https://www.linkedin.com/in/maria-eduarda-borges-2866a637a/)  
- [GitHub](https://github.com/alohamadu)
