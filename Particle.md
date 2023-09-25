
# 이미지

### 헤더 파일
```c++
BEGIN(Engine)
class CParticleSystem;
END
```

```
{
   CParticleSystem* m_pMisc_Dust01Effect;
}
```
---

### Add_Component
```
	FAILED_CHECK_RETURN(CComposite::Add_Component(LEVEL_STATIC, TEXT("Prototype_GameObject_Misc_Dust01"),
		TEXT("Com_Misc_Dust01"), reinterpret_cast<CComponent**>(&/*Particle Name*/)), E_FAIL);
```

![Misc_Dust01](https://github.com/DaewoongP/3DTeamPortfolio/assets/125209119/621185e1-4961-4e53-aa1d-9b9c2038a39a)
