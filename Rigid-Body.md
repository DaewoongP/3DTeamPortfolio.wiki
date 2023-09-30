# Rigid Body
- RIGIDBODYDESC
```c++
// RIGIDBODYDESC
_char szCollisionTag[MAX_PATH] = "";
class CGameObject* pOwnerObject = { nullptr };
_bool isStatic = { false };
_bool isTrigger = { false };
_bool isGravity = { true };
_float3 vInitPosition = _float3(0.f, 0.f, 0.f);
_float4 vInitRotation = _float4(0.f, 0.f, 0.f, 1.f);
_float3 vOffsetPosition = _float3(0.f, 0.f, 0.f);
_float4 vOffsetRotation = _float4(0.f, 0.f, 0.f, 1.f);
_float fStaticFriction = { 0.f };
_float fDynamicFriction = { 0.f };
_float fRestitution = { 0.f };
PxGeometry* pGeometry = { nullptr };
_uint eConstraintFlag;
COLLISIONFLAG eThisCollsion;
PxU32 eCollisionFlag;
_float4	vDebugColor = _float4(0.f, 1.f, 0.f, 1.f);
void*	pCollisionData = { nullptr };
```

- szCollisionTag : 충돌했을시 상대객체에 전달해주기위한 태그값입니다.
- pOwnerObject : 충돌감지를 위해 처리한 오브젝트 포인터입니다.
- isStatic : 리지드바디가 동적으로 움직이게할지, 멈춰있게할지 정하는 bool 변수입니다.
- isTrigger : 리지드바디가 다른물체에 의해서 충돌하였을때 서로 부딪힐지 통과시킬지 선택하는 bool 변수 입니다.
- isGravity : 리지드바디가 중력영향을 받을지 선택하는 bool변수입니다.
- vInitPosition : 리지드바디를 사용할때 초기 포지션세팅을 위한 변수입니다. (초기세팅에만 들어가면 되는값입니다. `Create_Collider` 함수에는 적용되지 않습니다.)
- vInitRotation : 리지드바디를 사용할때 초기 로테이션세팅을 위한 변수입니다. (쿼터니언 사용) (초기세팅에만 들어가면 되는값입니다. `Create_Collider` 함수에는 적용되지 않습니다.)
- vOffsetPosition : 콜라이더가 객체 중심에서 얼마나 떨어져있는지에 대한 변수입니다.
- vOffsetRotations : 콜라이더가 객체의 로테이션값에서 얼마나 회전되어 있는지에 대한 변수입니다. (로테이션과 포지션은 R * T 연산으로 들어갑니다.)
- vStaticFriction : 리지드바디가 정지상태에서 움직임을 시작할때까지의 힘이 얼마나 들어가는지에 대한 값입니다 (0 ~ 1, 증가할수록 움직일때까지의 힘이 많이 들어감)
- vDynamicFriction : 리지드바디가 움직이는 상태에서 멈출때까지의 힘이 얼마나 들어가는지에 대한 값입니다. (0 ~ 1, 증가할수록 빠르게 멈춤)
- vRestitution : 리지드바디가 다른 리지드바디와 충돌하였을때 얼마나 튕겨나가는지(탄성)에 대한 값입니다. (0 ~ 1, 증가할수록 탄성이 심해짐.)
- pGeometry : 리지드바디의 모양을 설정하는 값입니다. (PxCapsuleGeometry, PxSphereGeometry, PxBoxGeometry ... 등)
- eConstraintFlag : 리지드바디의 움직임을 제한하는 값입니다 (아래에서 상세 서술)
- eThisCollsion : 리지드바디의 충돌 함수가 처리 될 객체의 플래그값 (플래그 아래에서 추가 서술)
- eCollisionFlag : 다른 리지드바디의 ThisCollision과 충돌하고 싶은 플래그값.
- vDebugColor : 디버깅 환경에서 리지드바디의 색을 결정합니다.
- pCollisionData : 충돌했을때 상대 Collision함수에서 받을 데이터를 결정합니다.

## 생성 예시 코드
```c++
CRigidBody::RIGIDBODYDESC RigidBodyDesc;
RigidBodyDesc.isStatic = false; // static - 고정된 물체 (true -> 고정) (false -> 움직임)
RigidBodyDesc.isTrigger = false; // 트리거임 원래 콜라이더 생각하시면됩니다.
RigidBodyDesc.vInitPosition = _float3(10.f, 0.f, 5.f); // -> 트랜스폼에다가 초기 포지션 줘도 적용 안됩니다 !! / 요기다 주셔야 합니다 (리지드 바디가 있는 경우만 해당)
RigidBodyDesc.vOffsetRotation = XMQuaternionRotationRollPitchYaw(0.f, 0.f, XMConvertToRadians(90.f)); // 각 매개변수 순서는 x,y,z 회전으로 생각하시면 됩니다. (무조건 쿼터니언 로테이션으로 float4 변수 주셔야합니다.)
RigidBodyDesc.fStaticFriction = 0.5f; // 가만히 있을때 움직이기 위한 최소 힘의 수치 0~1
RigidBodyDesc.fDynamicFriction = 0.5f; // 움직일때 멈추기위한 마찰력? 0~1
RigidBodyDesc.fRestitution = 0.f; // 탄성값이 얼마나 들어갈 것인가 0~1 -> 1로주면 많이튑니다 보통 0으로줍니다.
PxCapsuleGeometry MyGeometry = PxCapsuleGeometry(0.5f, 1.f); // 기본생성자를 통해 리지드바디의 모양을 설정할 수 있습니다.
// PxSphereGeometry MyGeometry = PxSphereGeometry(1.f);
// PxBoxGeometry MyGeometry = PxBoxGeometry(0.5f, 0.5f, 0.5f);
RigidBodyDesc.pGeometry = &MyGeometry; // 위에서 만든거 넣어주시면됩니다.
RigidBodyDesc.eConstraintFlag = CRigidBody::AllRot; // 움직임을 제한할 값을 넣어주면 됩니다. (ex allrot의 경우 로테이션을 하지않습니다.)
RigidBodyDesc.vDebugColor = _float4(0.f, 1.f, 0.f, 1.f); // 디버그 컬러
RigidBodyDesc.pOwnerObject = this; // 디스포인터 넣어주셔야 안터집니다 !!
strcpy_s(RigidBodyDesc.szCollisionTag, MAX_PATH, "충돌 판단을 위한 CollisionTag입니다. 여기에 값을 대입하시면 다른 콜라이더에서 이 태그값을 통해 판단이 가능합니다.");
RigidBodyDesc.eThisCollsion = COL_PLAYER; // 내 콜리전 플래그
RigidBodyDesc.eCollisionFlag = COL_ENEMY | COL_MAGIC | COL...~; // 상대 콜리전 플래그
RigidBodyDesc.pCollisionData = MyDataDesc;
/* Com_RigidBody */
if (FAILED(CComposite::Add_Component(LEVEL_STATIC, TEXT("Prototype_Component_RigidBody"),
    TEXT("Com_RigidBody"), reinterpret_cast<CComponent**>(&m_pRigidBody), &RigidBodyDesc)))
{
    MSG_BOX("Failed CTest_Player Add_Component : (Com_RigidBody)");
    return E_FAIL;
}
```

## ConstraintFlag
- 움직임을 제한하는 flag입니다.
- 객체 자체에 처리하는 변수입니다 (각각의 콜라이더에는 적용 불가능)
- `Set_Constraint` 함수를 통해 제어 가능합니다.
```c++
enum RigidBodyConstraint
{
    None = 0,                               // 움직임 제한 없음. (Default)
    RotX = 1 << 0,                          // X축 회전 안함
    RotY = 1 << 1,                          // Y축 회전 안함
    RotZ = 1 << 2,                          // Z축 회전 안함
    TransX = 1 << 3,                        // X방향 이동 안함
    TransY = 1 << 4,                        // Y방향 이동 안함
    TransZ = 1 << 5,                        // Z방향 이동 안함

    AllRot = RotX | RotY | RotZ,            // 회전 전부 안함
    AllTrans = TransX | TransY | TransZ,    // 이동 전부 안함
    All = AllRot | AllTrans                 // 회전 및 이동 안함 (사실상 Static에 가깝습니다)
};
```

- 예시
```c++
RigidBodyDesc.eConstraintFlag = CRigidBody::AllRot; // 로테이션 제한
RigidBodyDesc.eConstraintFlag = CRigidBody::RotX | CRigidBody::RotZ; // X,Z 축 회전 제한
RigidBodyDesc.eConstraintFlag = CRigidBody::TransX | CRigidBody::TransY; // X,Y 방향 이동 제한
RigidBodyDesc.eConstraintFlag = CRigidBody::All; // 전부 제한 (권장하지 않습니다.)
```

## COLLISIONFLAG
- 충돌을 누구와 할지 처리하는 플래그입니다.
- 아래 Enum 헤더 파일에 추가할 플래그를 넣어주시면 됩니다(ex. COL_MAGIC 등등)
- 최대치인 4byte (32비트) 까지 가능하지만 안정성을 위해 29개 까지 제한하였습니다.
```c++
// Engine_Enum.h
enum COLLISIONFLAG
{
	COL_PLAYER = 1 << 0,
	COL_ENEMY = 1 << 1,

	// ... 계속 추가해주시면 됩니다!!

	COL_TEST = 1 << 29, // 충돌 가능한 최대치입니다.
			// 이 TEST를 지우고 추가하실때는 저한테 말씀해주세요


	COL_ALL = (1 << 30) - 1, // 다른 모든 객체와 충돌
};
```


## 복붙용 코드
```c++
CRigidBody::RIGIDBODYDESC RigidBodyDesc;
RigidBodyDesc.isStatic = ;
RigidBodyDesc.isTrigger = ;
RigidBodyDesc.isGravity = ;
RigidBodyDesc.vInitPosition = ;
RigidBodyDesc.vInitRotation = ;
RigidBodyDesc.vOffsetPosition = ;
RigidBodyDesc.vOffsetRotation = ;
RigidBodyDesc.fStaticFriction = ;
RigidBodyDesc.fDynamicFriction = ;
RigidBodyDesc.fRestitution = ;
PxCapsuleGeometry MyGeometry = ;
// PxCapsuleGeometry(0.5f, 1.f);
// PxSphereGeometry MyGeometry = PxSphereGeometry(1.f);
// PxBoxGeometry MyGeometry = PxBoxGeometry(0.5f, 0.5f, 0.5f);
RigidBodyDesc.pGeometry = &MyGeometry;
RigidBodyDesc.eConstraintFlag = ;
RigidBodyDesc.eThisCollsion = ;
RigidBodyDesc.eCollisionFlag = ;
RigidBodyDesc.vDebugColor = ;
RigidBodyDesc.pOwnerObject = this;
RigidBodyDesc.pCollisionData = ;
strcpy_s(RigidBodyDesc.szCollisionTag, MAX_PATH, 태그값을 넣어주세요);

/* Com_RigidBody */
if (FAILED(CComposite::Add_Component(LEVEL_STATIC, TEXT("Prototype_Component_RigidBody"),
    TEXT("Com_RigidBody"), reinterpret_cast<CComponent**>(&변수이름), &RigidBodyDesc)))
{
    메세지 박스 대입
    return E_FAIL;
}
```