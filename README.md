# Remodelagem-jogo-roblox

Aqui estão alguns exemplos de código que podem ser úteis para diversas mecânicas do seu jogo no Unity. Vou cobrir scripts básicos para movimentação do personagem, coleta de itens, e o comportamento de um inimigo.

# 1. Movimentação do Personagem

```csharp
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        float moveX = Input.GetAxis("Horizontal");
        float moveZ = Input.GetAxis("Vertical");
        
        Vector3 movement = new Vector3(moveX, 0, moveZ) * moveSpeed;
        rb.MovePosition(transform.position + movement * Time.deltaTime);
    }
}
```

# 2. Coleta de Itens

```csharp
using UnityEngine;

public class Collectible : MonoBehaviour
{
    public int points = 1;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            // Adicione os pontos ao sistema de score
            ScoreManager.instance.AddScore(points);
            Destroy(gameObject); // Remove o coletável da cena
        }
    }
}
```

# 3. Gerenciamento de Score

```csharp
using UnityEngine;
using UnityEngine.UI;

public class ScoreManager : MonoBehaviour
{
    public static ScoreManager instance;
    public int score = 0;
    public Text scoreText;

    void Awake()
    {
        if (instance == null)
            instance = this;
    }

    public void AddScore(int points)
    {
        score += points;
        UpdateScoreText();
    }

    void UpdateScoreText()
    {
        scoreText.text = "Score: " + score;
    }
}
```

# 4. Comportamento do Inimigo

```csharp
using UnityEngine;

public class EnemyAI : MonoBehaviour
{
    public float moveSpeed;
    public Transform player;
    
    void Update()
    {
        if (player != null)
        {
            Vector3 direction = (player.position - transform.position).normalized;
            transform.position += direction * moveSpeed * Time.deltaTime;
        }
    }
}
```

# 5. Interface do Usuário (UI)

Para a HUD, você pode usar o sistema de UI do Unity. Para atualizar o texto da pontuação, você pode usar o script `ScoreManager` acima.

- Criar um Canvas:
    - No Unity, clique com o botão direito na Hierarquia > UI > Canvas.
    - Dentro do Canvas, clique com o botão direito > UI > Text para criar um texto.

- Atribuir o Texto ao `ScoreManager`:
    - Arraste o objeto de texto no campo `scoreText` do `ScoreManager` no Inspetor.

# Configuração no Unity

- Adicionar Componentes: Certifique-se de que todos os objetos que precisam de scripts possuam os componentes corretamente.
- Tags: Adicione a tag "Player" ao objeto do jogador para que os scripts de coleta e IA funcionem corretamente.
- Physics: Aplique `Rigidbody` nos objetos e ajustes de colisão conforme necessário.

Com esses scripts, você terá uma base sólida para o seu jogo.
